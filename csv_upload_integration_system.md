# 📊 CSV工程管理アップロードシステム設計書
## 製造工程データの自動取込・可視化システム

---

## 1. システム概要

### 1.1 目的
製造工程管理のCSVファイルをアップロードするだけで、リアルタイム工程管理表を自動生成し、進捗状況を色分けで可視化するシステムの構築。

### 1.2 機能要件
- **CSVアップロード**: ドラッグ&ドロップによる簡単アップロード
- **自動パース**: CSVデータの自動解析・変換
- **動的表示**: 工程管理表のリアルタイム生成
- **色分け表示**: 進捗状況に応じた視覚的フィードバック
- **データ統合**: 既存生産管理システムとの完全統合

---

## 2. 画像分析・CSVスキーマ設計

### 2.1 工程管理表構造分析

#### 📋 基本情報項目
```yaml
基本項目:
  受付No: "24112, 25559, 25506..."  # プライマリキー
  追加No: "15, 200, 39..."          # サブキー
  工程: "ラッピング, Vカット..."     # 工程種別
  現場名: "東京日原八丈子市東浅川町..." # 施工現場
  データ更新: "-16°19'5\"材料用..."  # 更新情報
  追加内容: "受付(ラ), AW(V)..."    # 追加詳細
  品名: "内容"                      # 製品名
  製作: "49, 3, 10..."             # 製作数量
  数量: "数値"                      # 処理数量
```

#### 🏭 工程別進捗項目
```yaml
工程項目:
  スリット:
    完了日時: "8/24 11:35 (17時9分) 完了"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  化粧鋼板:
    完了日時: "8/26 10:26 (19分) 完了"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  化粧鋼板カット:
    完了日時: "8/26 13:05 (56分) 完了" 
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  基材カット:
    完了日時: "8/27 9:07 (192分) 完了"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  モルダー:
    完了日時: "8/27 11:15 (345分) 完了"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  ラッピング:
    完了日時: "進行中, 完了, 未着手"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  後加工:
    完了日時: "完了日時または状態"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
    
  梱包:
    完了日時: "完了日時または状態"
    状態: completed|in_progress|problem|pending
    表示色: green|blue|red|yellow|white
```

### 2.2 CSVスキーマ定義

#### 📄 標準CSVフォーマット
```csv
# 製造工程管理CSV v1.0
受付No,追加No,工程,現場名,データ更新,追加内容,品名,製作,数量,スリット_状態,スリット_完了日時,スリット_作業時間,化粧鋼板_状態,化粧鋼板_完了日時,化粧鋼板_作業時間,化粧鋼板カット_状態,化粧鋼板カット_完了日時,化粧鋼板カット_作業時間,基材カット_状態,基材カット_完了日時,基材カット_作業時間,モルダー_状態,モルダー_完了日時,モルダー_作業時間,ラッピング_状態,ラッピング_完了日時,ラッピング_作業時間,後加工_状態,後加工_完了日時,後加工_作業時間,梱包_状態,梱包_完了日時,梱包_作業時間
24112,15,ラッピング,東京日原八丈子市東浅川町,-16°19'5"材料用,受付(ラ),内容,49,49,completed,8/24 11:35,17,completed,8/26 10:26,19,completed,8/26 13:05,56,completed,8/27 9:07,192,completed,8/27 11:15,345,,,,,,,,,,
25559,200,Vカット,西東京市保谷5丁目,-7㎜り直し,AW(V),内容,3,3,completed,8/26 10:26,19,completed,8/26 13:05,56,completed,8/27 9:07,192,completed,8/27 11:15,345,,,,,,,,,,,,
```

#### 🔍 状態値定義
```yaml
状態値:
  completed: "完了"     # 緑色背景
  in_progress: "進行中" # 青色背景  
  problem: "問題発生"   # 赤色背景
  delayed: "遅延"       # オレンジ色背景
  pending: "待機"       # 黄色背景
  not_started: "未着手" # 白色背景
```

---

## 3. システム実装設計

### 3.1 バックエンド実装

#### 🗄️ 拡張データモデル
```python
# models/csv_integration.py
import uuid
from django.db import models
from django.contrib.auth.models import User
import json

class CSVUploadSession(models.Model):
    """CSVアップロードセッション管理"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # アップロード情報
    filename = models.CharField(max_length=255)
    file_path = models.CharField(max_length=500)
    file_size = models.BigIntegerField()
    upload_timestamp = models.DateTimeField(auto_now_add=True)
    
    # 処理状況
    status = models.CharField(max_length=20, choices=[
        ('UPLOADED', 'アップロード完了'),
        ('PARSING', '解析中'),
        ('PROCESSED', '処理完了'),
        ('ERROR', 'エラー')
    ], default='UPLOADED')
    
    # 統計情報
    total_records = models.IntegerField(default=0)
    processed_records = models.IntegerField(default=0)
    error_records = models.IntegerField(default=0)
    
    # ユーザー情報
    uploaded_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    
    # 処理結果
    processing_log = models.TextField(blank=True)
    error_details = models.JSONField(default=dict)

class ProcessRecord(models.Model):
    """工程記録 - CSVから生成"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # CSV セッション関連
    upload_session = models.ForeignKey(CSVUploadSession, on_delete=models.CASCADE)
    csv_row_number = models.IntegerField()  # CSV上の行番号
    
    # 基本情報
    reception_no = models.CharField(max_length=20, db_index=True)
    additional_no = models.CharField(max_length=20, blank=True)
    process_type = models.CharField(max_length=100)
    site_name = models.CharField(max_length=200)
    data_update = models.CharField(max_length=200, blank=True)
    additional_content = models.CharField(max_length=100, blank=True)
    product_name = models.CharField(max_length=100, blank=True)
    production_quantity = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    process_quantity = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    
    # 工程別詳細 (JSON形式で保存)
    process_details = models.JSONField(default=dict)
    """
    process_details 構造例:
    {
        "slit": {
            "status": "completed",
            "completed_datetime": "2024-08-24T11:35:00",
            "working_time": 17,
            "notes": ""
        },
        "decorative_steel": {
            "status": "in_progress", 
            "completed_datetime": null,
            "working_time": null,
            "notes": ""
        },
        // ... 他工程
    }
    """
    
    # メタデータ
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

class ProcessStandardDefinition(models.Model):
    """工程標準定義マスター"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 工程情報
    process_code = models.CharField(max_length=50, unique=True)
    process_name = models.CharField(max_length=100)
    display_name = models.CharField(max_length=100)
    
    # CSV マッピング情報
    csv_column_pattern = models.CharField(max_length=100)  # "スリット_", "化粧鋼板_"
    column_order = models.IntegerField(default=0)
    
    # 表示設定
    display_color_completed = models.CharField(max_length=7, default="#4CAF50")  # 緑
    display_color_in_progress = models.CharField(max_length=7, default="#2196F3")  # 青
    display_color_problem = models.CharField(max_length=7, default="#F44336")  # 赤
    display_color_pending = models.CharField(max_length=7, default="#FFC107")  # 黄
    display_color_not_started = models.CharField(max_length=7, default="#FFFFFF")  # 白
    
    # 工程設定
    is_active = models.BooleanField(default=True)
    requires_quality_check = models.BooleanField(default=False)
    estimated_duration = models.DurationField(null=True, blank=True)
    
    created_at = models.DateTimeField(auto_now_add=True)
```

#### 🔧 CSV処理エンジン
```python
# services/csv_processor.py
import pandas as pd
import numpy as np
from datetime import datetime
from typing import Dict, List, Optional
import re

class CSVProcessorEngine:
    """CSV処理エンジン"""
    
    PROCESS_COLUMNS = [
        'スリット', '化粧鋼板', '化粧鋼板カット', '基材カット', 
        'モルダー', 'ラッピング', '後加工', '梱包'
    ]
    
    STATUS_MAPPING = {
        '完了': 'completed',
        '進行中': 'in_progress', 
        '問題': 'problem',
        '遅延': 'delayed',
        '待機': 'pending',
        '': 'not_started',
        None: 'not_started'
    }
    
    def __init__(self, upload_session: CSVUploadSession):
        self.upload_session = upload_session
        self.df = None
        self.processed_records = []
        self.errors = []
    
    def process_csv_file(self, file_path: str) -> Dict:
        """CSVファイルの処理メイン関数"""
        try:
            # 1. CSVファイル読み込み
            self.df = pd.read_csv(file_path, encoding='utf-8')
            self.upload_session.total_records = len(self.df)
            self.upload_session.save()
            
            # 2. データ検証
            validation_result = self._validate_csv_structure()
            if not validation_result['is_valid']:
                return {
                    'success': False,
                    'errors': validation_result['errors']
                }
            
            # 3. データ変換・処理
            for index, row in self.df.iterrows():
                try:
                    record = self._process_row(row, index + 1)
                    self.processed_records.append(record)
                    self.upload_session.processed_records += 1
                except Exception as e:
                    self.errors.append({
                        'row': index + 1,
                        'error': str(e)
                    })
                    self.upload_session.error_records += 1
                
                self.upload_session.save()
            
            # 4. データベース保存
            self._save_to_database()
            
            return {
                'success': True,
                'processed_records': self.upload_session.processed_records,
                'error_records': self.upload_session.error_records,
                'errors': self.errors
            }
            
        except Exception as e:
            self.upload_session.status = 'ERROR'
            self.upload_session.error_details = {'general_error': str(e)}
            self.upload_session.save()
            return {
                'success': False,
                'errors': [str(e)]
            }
    
    def _validate_csv_structure(self) -> Dict:
        """CSV構造検証"""
        required_columns = [
            '受付No', '工程', '現場名', '品名', '製作', '数量'
        ]
        
        errors = []
        missing_columns = [col for col in required_columns if col not in self.df.columns]
        
        if missing_columns:
            errors.append(f"必須列が不足しています: {', '.join(missing_columns)}")
        
        # 工程列の検証
        process_columns = [col for col in self.df.columns 
                          if any(proc in col for proc in self.PROCESS_COLUMNS)]
        
        if not process_columns:
            errors.append("工程関連の列が見つかりません")
        
        return {
            'is_valid': len(errors) == 0,
            'errors': errors
        }
    
    def _process_row(self, row: pd.Series, row_number: int) -> ProcessRecord:
        """行データ処理"""
        
        # 基本情報抽出
        basic_info = {
            'reception_no': str(row.get('受付No', '')),
            'additional_no': str(row.get('追加No', '')),
            'process_type': str(row.get('工程', '')),
            'site_name': str(row.get('現場名', '')),
            'data_update': str(row.get('データ更新', '')),
            'additional_content': str(row.get('追加内容', '')),
            'product_name': str(row.get('品名', '')),
            'production_quantity': self._safe_float(row.get('製作', 0)),
            'process_quantity': self._safe_float(row.get('数量', 0))
        }
        
        # 工程別詳細情報処理
        process_details = {}
        for process in self.PROCESS_COLUMNS:
            process_info = self._extract_process_info(row, process)
            if process_info:
                process_details[self._normalize_process_name(process)] = process_info
        
        # ProcessRecord インスタンス作成
        record = ProcessRecord(
            upload_session=self.upload_session,
            csv_row_number=row_number,
            **basic_info,
            process_details=process_details
        )
        
        return record
    
    def _extract_process_info(self, row: pd.Series, process_name: str) -> Optional[Dict]:
        """工程情報抽出"""
        status_col = f"{process_name}_状態"
        datetime_col = f"{process_name}_完了日時"
        time_col = f"{process_name}_作業時間"
        
        # 状態情報取得
        status_raw = row.get(status_col, '')
        if pd.isna(status_raw):
            status_raw = ''
        
        # 完了日時パース
        datetime_raw = row.get(datetime_col, '')
        completed_datetime = self._parse_datetime(datetime_raw) if datetime_raw else None
        
        # 作業時間取得
        working_time = self._safe_int(row.get(time_col, 0))
        
        # ステータス判定（完了日時がある場合は完了扱い）
        if completed_datetime:
            status = 'completed'
        else:
            status = self._determine_status(status_raw)
        
        return {
            'status': status,
            'completed_datetime': completed_datetime.isoformat() if completed_datetime else None,
            'working_time': working_time,
            'notes': str(status_raw) if status_raw else ''
        }
    
    def _determine_status(self, status_raw: str) -> str:
        """ステータス判定"""
        status_raw = str(status_raw).strip()
        
        # キーワードベース判定
        if '完了' in status_raw:
            return 'completed'
        elif '進行' in status_raw or '実行' in status_raw:
            return 'in_progress'
        elif '問題' in status_raw or 'エラー' in status_raw:
            return 'problem'
        elif '遅延' in status_raw:
            return 'delayed'
        elif '待機' in status_raw or '予定' in status_raw:
            return 'pending'
        else:
            return 'not_started'
    
    def _parse_datetime(self, datetime_str: str) -> Optional[datetime]:
        """日時文字列解析"""
        if not datetime_str or pd.isna(datetime_str):
            return None
        
        datetime_str = str(datetime_str).strip()
        
        # パターン: "8/24 11:35 (17時9分) 完了"
        pattern = r'(\d{1,2})/(\d{1,2})\s+(\d{1,2}):(\d{2})'
        match = re.search(pattern, datetime_str)
        
        if match:
            month, day, hour, minute = match.groups()
            # 現在年を使用
            current_year = datetime.now().year
            try:
                return datetime(current_year, int(month), int(day), int(hour), int(minute))
            except ValueError:
                return None
        
        return None
    
    def _normalize_process_name(self, process_name: str) -> str:
        """工程名正規化"""
        mapping = {
            'スリット': 'slit',
            '化粧鋼板': 'decorative_steel', 
            '化粧鋼板カット': 'decorative_steel_cut',
            '基材カット': 'base_material_cut',
            'モルダー': 'molding',
            'ラッピング': 'wrapping',
            '後加工': 'post_processing',
            '梱包': 'packaging'
        }
        return mapping.get(process_name, process_name.lower())
    
    def _safe_float(self, value) -> float:
        """安全な float 変換"""
        try:
            if pd.isna(value):
                return 0.0
            return float(value)
        except (ValueError, TypeError):
            return 0.0
    
    def _safe_int(self, value) -> int:
        """安全な int 変換"""
        try:
            if pd.isna(value):
                return 0
            return int(float(value))
        except (ValueError, TypeError):
            return 0
    
    def _save_to_database(self):
        """データベース保存"""
        ProcessRecord.objects.bulk_create(self.processed_records)
        
        # 統計更新
        self.upload_session.status = 'PROCESSED'
        self.upload_session.processing_log = f"正常処理: {len(self.processed_records)}件, エラー: {len(self.errors)}件"
        self.upload_session.save()
```

### 3.2 フロントエンド実装

#### 📤 CSVアップロードコンポーネント
```typescript
// components/CSVUploader.tsx
import React, { useState, useCallback } from 'react';
import { useDropzone } from 'react-dropzone';
import { Card, Button, ProgressBar, Alert, Table } from 'react-bootstrap';
import { uploadCSV, getUploadStatus } from '../services/csvService';

interface UploadResult {
  success: boolean;
  uploadId: string;
  processedRecords: number;
  errorRecords: number;
  errors: string[];
}

const CSVUploader: React.FC = () => {
  const [uploading, setUploading] = useState(false);
  const [uploadResult, setUploadResult] = useState<UploadResult | null>(null);
  const [processingProgress, setProcessingProgress] = useState(0);

  const onDrop = useCallback(async (acceptedFiles: File[]) => {
    const file = acceptedFiles[0];
    if (!file) return;

    // ファイル検証
    if (!file.name.endsWith('.csv')) {
      alert('CSVファイルを選択してください');
      return;
    }

    setUploading(true);
    setProcessingProgress(0);

    try {
      // アップロード実行
      const result = await uploadCSV(file);
      
      if (result.success) {
        // 処理状況監視
        await monitorProcessing(result.uploadId);
      } else {
        setUploadResult(result);
      }
    } catch (error) {
      console.error('Upload error:', error);
      setUploadResult({
        success: false,
        uploadId: '',
        processedRecords: 0,
        errorRecords: 0,
        errors: ['アップロードエラーが発生しました']
      });
    } finally {
      setUploading(false);
    }
  }, []);

  const monitorProcessing = async (uploadId: string) => {
    const pollInterval = setInterval(async () => {
      try {
        const status = await getUploadStatus(uploadId);
        
        setProcessingProgress(
          (status.processedRecords / status.totalRecords) * 100
        );

        if (status.status === 'PROCESSED' || status.status === 'ERROR') {
          clearInterval(pollInterval);
          setUploadResult(status);
        }
      } catch (error) {
        clearInterval(pollInterval);
        console.error('Status polling error:', error);
      }
    }, 1000);
  };

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: {
      'text/csv': ['.csv']
    },
    multiple: false
  });

  return (
    <div className="csv-uploader">
      <Card>
        <Card.Header>
          <h5>📊 工程管理CSVアップロード</h5>
        </Card.Header>
        <Card.Body>
          {!uploading && !uploadResult && (
            <div
              {...getRootProps()}
              className={`dropzone ${isDragActive ? 'drag-active' : ''}`}
              style={{
                border: '2px dashed #ccc',
                borderRadius: '8px',
                padding: '40px',
                textAlign: 'center',
                cursor: 'pointer',
                backgroundColor: isDragActive ? '#f0f8ff' : '#fafafa'
              }}
            >
              <input {...getInputProps()} />
              <div className="upload-instructions">
                <div className="upload-icon">📁</div>
                <h6>CSVファイルをドラッグ&ドロップ</h6>
                <p>または <Button variant="outline-primary" size="sm">ファイル選択</Button></p>
                <small className="text-muted">
                  対応形式: CSV (.csv)<br/>
                  最大ファイルサイズ: 10MB
                </small>
              </div>
            </div>
          )}

          {uploading && (
            <div className="upload-progress">
              <h6>📤 処理中...</h6>
              <ProgressBar 
                now={processingProgress} 
                label={`${Math.round(processingProgress)}%`}
                animated 
              />
              <div className="progress-info mt-2">
                <small>CSVファイルを解析し、工程データを処理しています...</small>
              </div>
            </div>
          )}

          {uploadResult && (
            <div className="upload-result">
              {uploadResult.success ? (
                <Alert variant="success">
                  <Alert.Heading>✅ アップロード完了</Alert.Heading>
                  <p>
                    <strong>処理完了:</strong> {uploadResult.processedRecords}件<br/>
                    {uploadResult.errorRecords > 0 && (
                      <>
                        <strong>エラー:</strong> {uploadResult.errorRecords}件<br/>
                      </>
                    )}
                  </p>
                  <div className="mt-3">
                    <Button 
                      variant="primary" 
                      onClick={() => window.location.href = '/production/processes'}
                    >
                      工程管理表を確認
                    </Button>
                    <Button 
                      variant="outline-secondary" 
                      className="ms-2"
                      onClick={() => {
                        setUploadResult(null);
                        setProcessingProgress(0);
                      }}
                    >
                      新しいファイルをアップロード
                    </Button>
                  </div>
                </Alert>
              ) : (
                <Alert variant="danger">
                  <Alert.Heading>❌ アップロードエラー</Alert.Heading>
                  <ul>
                    {uploadResult.errors.map((error, index) => (
                      <li key={index}>{error}</li>
                    ))}
                  </ul>
                  <div className="mt-3">
                    <Button 
                      variant="outline-danger"
                      onClick={() => setUploadResult(null)}
                    >
                      再試行
                    </Button>
                  </div>
                </Alert>
              )}
            </div>
          )}
        </Card.Body>
      </Card>

      {/* CSVフォーマット案内 */}
      <Card className="mt-4">
        <Card.Header>
          <h6>📋 CSVフォーマット要件</h6>
        </Card.Header>
        <Card.Body>
          <div className="format-requirements">
            <h6>必須列:</h6>
            <ul>
              <li><code>受付No</code> - 受付番号（必須）</li>
              <li><code>工程</code> - 工程種別</li>
              <li><code>現場名</code> - 施工現場名</li>
              <li><code>品名</code> - 製品名</li>
              <li><code>製作</code> - 製作数量</li>
              <li><code>数量</code> - 処理数量</li>
            </ul>
            
            <h6>工程列（任意）:</h6>
            <ul>
              <li><code>[工程名]_状態</code> - 工程の状態</li>
              <li><code>[工程名]_完了日時</code> - 完了日時</li>
              <li><code>[工程名]_作業時間</code> - 作業時間（分）</li>
            </ul>
            
            <div className="mt-3">
              <Button variant="outline-info" size="sm">
                📥 サンプルCSVダウンロード
              </Button>
            </div>
          </div>
        </Card.Body>
      </Card>
    </div>
  );
};

export default CSVUploader;
```

#### 📊 動的工程管理表コンポーネント
```typescript
// components/DynamicProcessTable.tsx
import React, { useState, useEffect } from 'react';
import { Table, Badge, Button, Card, Form, InputGroup } from 'react-bootstrap';
import { getProcessRecords, updateProcessStatus } from '../services/processService';

interface ProcessRecord {
  id: string;
  receptionNo: string;
  additionalNo?: string;
  processType: string;
  siteName: string;
  productName: string;
  productionQuantity: number;
  processDetails: ProcessDetails;
}

interface ProcessDetails {
  [key: string]: {
    status: 'completed' | 'in_progress' | 'problem' | 'delayed' | 'pending' | 'not_started';
    completedDatetime?: string;
    workingTime?: number;
    notes?: string;
  };
}

const PROCESS_COLUMNS = [
  { key: 'slit', name: 'スリット', width: '120px' },
  { key: 'decorative_steel', name: '化粧鋼板', width: '120px' },
  { key: 'decorative_steel_cut', name: '化粧鋼板カット', width: '140px' },
  { key: 'base_material_cut', name: '基材カット', width: '120px' },
  { key: 'molding', name: 'モルダー', width: '120px' },
  { key: 'wrapping', name: 'ラッピング', width: '120px' },
  { key: 'post_processing', name: '後加工', width: '120px' },
  { key: 'packaging', name: '梱包', width: '120px' }
];

const STATUS_COLORS = {
  completed: '#4CAF50',      // 緑
  in_progress: '#2196F3',    // 青
  problem: '#F44336',        // 赤
  delayed: '#FF9800',        // オレンジ
  pending: '#FFC107',        // 黄
  not_started: '#FFFFFF'     // 白
};

const STATUS_ICONS = {
  completed: '✅',
  in_progress: '🔄',
  problem: '🚨',
  delayed: '⏰',
  pending: '⏳',
  not_started: ''
};

const DynamicProcessTable: React.FC = () => {
  const [records, setRecords] = useState<ProcessRecord[]>([]);
  const [loading, setLoading] = useState(true);
  const [searchTerm, setSearchTerm] = useState('');
  const [statusFilter, setStatusFilter] = useState('all');

  useEffect(() => {
    loadProcessRecords();
  }, []);

  const loadProcessRecords = async () => {
    try {
      setLoading(true);
      const data = await getProcessRecords();
      setRecords(data);
    } catch (error) {
      console.error('Failed to load process records:', error);
    } finally {
      setLoading(false);
    }
  };

  const filteredRecords = records.filter(record => {
    const matchesSearch = 
      record.receptionNo.toLowerCase().includes(searchTerm.toLowerCase()) ||
      record.siteName.toLowerCase().includes(searchTerm.toLowerCase()) ||
      record.productName.toLowerCase().includes(searchTerm.toLowerCase());
    
    if (!matchesSearch) return false;
    
    if (statusFilter === 'all') return true;
    
    // ステータスフィルタリング
    return Object.values(record.processDetails).some(
      process => process.status === statusFilter
    );
  });

  const getStatusStyle = (status: string) => ({
    backgroundColor: STATUS_COLORS[status as keyof typeof STATUS_COLORS] || STATUS_COLORS.not_started,
    color: status === 'not_started' ? '#333' : '#fff',
    border: status === 'not_started' ? '1px solid #ddd' : 'none',
    minHeight: '60px',
    position: 'relative' as const,
    padding: '8px'
  });

  const formatDateTime = (datetime: string | undefined) => {
    if (!datetime) return '';
    const date = new Date(datetime);
    return `${date.getMonth() + 1}/${date.getDate()} ${date.getHours()}:${date.getMinutes().toString().padStart(2, '0')}`;
  };

  const formatWorkingTime = (minutes: number | undefined) => {
    if (!minutes) return '';
    const hours = Math.floor(minutes / 60);
    const mins = minutes % 60;
    return hours > 0 ? `${hours}時間${mins}分` : `${mins}分`;
  };

  return (
    <div className="dynamic-process-table">
      {/* ヘッダー・検索・フィルター */}
      <Card className="mb-4">
        <Card.Header className="d-flex justify-content-between align-items-center">
          <h5>📊 工程管理表</h5>
          <div className="d-flex gap-2">
            <Button variant="outline-primary" size="sm" onClick={loadProcessRecords}>
              🔄 更新
            </Button>
            <Button variant="success" size="sm" href="/upload-csv">
              📤 CSVアップロード
            </Button>
          </div>
        </Card.Header>
        <Card.Body>
          <div className="filters d-flex gap-3 align-items-center">
            <InputGroup style={{ width: '300px' }}>
              <InputGroup.Text>🔍</InputGroup.Text>
              <Form.Control
                type="text"
                placeholder="受付No、現場名、品名で検索..."
                value={searchTerm}
                onChange={(e) => setSearchTerm(e.target.value)}
              />
            </InputGroup>
            
            <Form.Select 
              value={statusFilter} 
              onChange={(e) => setStatusFilter(e.target.value)}
              style={{ width: '200px' }}
            >
              <option value="all">全ての状態</option>
              <option value="completed">✅ 完了</option>
              <option value="in_progress">🔄 進行中</option>
              <option value="problem">🚨 問題発生</option>
              <option value="delayed">⏰ 遅延</option>
              <option value="pending">⏳ 待機</option>
              <option value="not_started">未着手</option>
            </Form.Select>
          </div>
        </Card.Body>
      </Card>

      {/* 工程管理表 */}
      <Card>
        <Card.Body className="p-0">
          <div className="table-responsive">
            <Table className="process-management-table mb-0">
              <thead className="table-dark">
                <tr>
                  <th style={{ minWidth: '80px' }}>受付No.</th>
                  <th style={{ minWidth: '60px' }}>追加No.</th>
                  <th style={{ minWidth: '100px' }}>工程</th>
                  <th style={{ minWidth: '200px' }}>現場名</th>
                  <th style={{ minWidth: '100px' }}>品名</th>
                  <th style={{ minWidth: '60px' }}>製作</th>
                  {PROCESS_COLUMNS.map(col => (
                    <th key={col.key} style={{ width: col.width }}>
                      {col.name}
                    </th>
                  ))}
                  <th style={{ minWidth: '100px' }}>アクション</th>
                </tr>
              </thead>
              <tbody>
                {loading ? (
                  <tr>
                    <td colSpan={PROCESS_COLUMNS.length + 6} className="text-center py-4">
                      <div className="d-flex justify-content-center align-items-center">
                        <div className="spinner-border spinner-border-sm me-2" role="status"></div>
                        読み込み中...
                      </div>
                    </td>
                  </tr>
                ) : filteredRecords.length === 0 ? (
                  <tr>
                    <td colSpan={PROCESS_COLUMNS.length + 6} className="text-center py-4">
                      <div className="text-muted">
                        📋 表示するデータがありません
                        {searchTerm && <><br/>検索条件: "{searchTerm}"</>}
                      </div>
                    </td>
                  </tr>
                ) : (
                  filteredRecords.map(record => (
                    <tr key={record.id}>
                      <td className="fw-bold">{record.receptionNo}</td>
                      <td>{record.additionalNo}</td>
                      <td>{record.processType}</td>
                      <td className="small">{record.siteName}</td>
                      <td>{record.productName}</td>
                      <td className="text-end">{record.productionQuantity}</td>
                      
                      {PROCESS_COLUMNS.map(col => {
                        const process = record.processDetails[col.key];
                        if (!process) {
                          return (
                            <td key={col.key} style={getStatusStyle('not_started')}>
                              <div className="process-cell">
                                <div className="status-indicator">未着手</div>
                              </div>
                            </td>
                          );
                        }
                        
                        return (
                          <td key={col.key} style={getStatusStyle(process.status)}>
                            <div className="process-cell">
                              <div className="status-indicator">
                                <span className="status-icon">
                                  {STATUS_ICONS[process.status]}
                                </span>
                              </div>
                              {process.completedDatetime && (
                                <div className="completion-info">
                                  <div className="completion-date">
                                    {formatDateTime(process.completedDatetime)}
                                  </div>
                                  {process.workingTime && (
                                    <div className="working-time">
                                      ({formatWorkingTime(process.workingTime)})
                                    </div>
                                  )}
                                </div>
                              )}
                              {process.status === 'in_progress' && (
                                <div className="progress-info">進行中</div>
                              )}
                              {process.status === 'problem' && (
                                <div className="problem-info">問題発生</div>
                              )}
                            </div>
                          </td>
                        );
                      })}
                      
                      <td>
                        <div className="d-flex flex-column gap-1">
                          <Button 
                            variant="outline-primary" 
                            size="sm"
                            onClick={() => window.location.href = `/process/${record.id}`}
                          >
                            詳細
                          </Button>
                          <Button 
                            variant="outline-success" 
                            size="sm"
                            onClick={() => handleQuickUpdate(record.id)}
                          >
                            更新
                          </Button>
                        </div>
                      </td>
                    </tr>
                  ))
                )}
              </tbody>
            </Table>
          </div>
        </Card.Body>
      </Card>

      <style jsx>{`
        .process-management-table {
          font-size: 0.85rem;
        }
        
        .process-cell {
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          text-align: center;
          height: 100%;
          min-height: 50px;
        }
        
        .status-indicator {
          font-weight: bold;
          margin-bottom: 2px;
        }
        
        .completion-info {
          font-size: 0.75rem;
          line-height: 1.1;
        }
        
        .completion-date {
          font-weight: 600;
        }
        
        .working-time {
          color: rgba(255,255,255,0.8);
          font-size: 0.7rem;
        }
        
        .progress-info, .problem-info {
          font-size: 0.75rem;
          font-weight: 600;
        }
        
        .table-responsive {
          max-height: 70vh;
          overflow-y: auto;
        }
        
        .process-management-table thead th {
          position: sticky;
          top: 0;
          z-index: 10;
        }
      `}</style>
    </div>
  );
};

const handleQuickUpdate = (recordId: string) => {
  // クイック更新モーダルを表示する処理
  console.log('Quick update for record:', recordId);
};

export default DynamicProcessTable;
```

---

## 4. API実装

### 4.1 アップロードAPI
```python
# views/csv_upload_api.py
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated
from django.core.files.storage import default_storage
from django.core.files.base import ContentFile
import os
import uuid
from ..models import CSVUploadSession
from ..services.csv_processor import CSVProcessorEngine

class CSVUploadView(APIView):
    permission_classes = [IsAuthenticated]
    
    def post(self, request):
        """CSVファイルアップロード"""
        
        # ファイル検証
        if 'file' not in request.FILES:
            return Response({
                'success': False,
                'errors': ['ファイルが選択されていません']
            }, status=status.HTTP_400_BAD_REQUEST)
        
        file = request.FILES['file']
        
        # ファイルサイズ制限 (10MB)
        if file.size > 10 * 1024 * 1024:
            return Response({
                'success': False,
                'errors': ['ファイルサイズが大きすぎます (最大10MB)']
            }, status=status.HTTP_400_BAD_REQUEST)
        
        # CSVファイル検証
        if not file.name.endswith('.csv'):
            return Response({
                'success': False,
                'errors': ['CSVファイルを選択してください']
            }, status=status.HTTP_400_BAD_REQUEST)
        
        try:
            # アップロードセッション作成
            upload_session = CSVUploadSession.objects.create(
                filename=file.name,
                file_size=file.size,
                uploaded_by=request.user,
                status='UPLOADED'
            )
            
            # ファイル保存
            file_path = f'csv_uploads/{upload_session.id}/{file.name}'
            saved_path = default_storage.save(file_path, ContentFile(file.read()))
            
            upload_session.file_path = saved_path
            upload_session.save()
            
            # 非同期処理開始
            from ..tasks import process_csv_async
            process_csv_async.delay(str(upload_session.id))
            
            return Response({
                'success': True,
                'upload_id': str(upload_session.id),
                'filename': file.name,
                'file_size': file.size
            })
            
        except Exception as e:
            return Response({
                'success': False,
                'errors': [f'アップロード処理でエラーが発生しました: {str(e)}']
            }, status=status.HTTP_500_INTERNAL_SERVER_ERROR)

class CSVUploadStatusView(APIView):
    permission_classes = [IsAuthenticated]
    
    def get(self, request, upload_id):
        """アップロード状況確認"""
        try:
            upload_session = CSVUploadSession.objects.get(id=upload_id)
            
            return Response({
                'upload_id': str(upload_session.id),
                'status': upload_session.status,
                'filename': upload_session.filename,
                'total_records': upload_session.total_records,
                'processed_records': upload_session.processed_records,
                'error_records': upload_session.error_records,
                'processing_log': upload_session.processing_log,
                'error_details': upload_session.error_details,
                'upload_timestamp': upload_session.upload_timestamp.isoformat()
            })
            
        except CSVUploadSession.DoesNotExist:
            return Response({
                'success': False,
                'errors': ['アップロードセッションが見つかりません']
            }, status=status.HTTP_404_NOT_FOUND)

# tasks.py (Celery非同期処理)
from celery import shared_task
from .models import CSVUploadSession
from .services.csv_processor import CSVProcessorEngine

@shared_task
def process_csv_async(upload_session_id: str):
    """CSV非同期処理タスク"""
    try:
        upload_session = CSVUploadSession.objects.get(id=upload_session_id)
        upload_session.status = 'PARSING'
        upload_session.save()
        
        # CSV処理実行
        processor = CSVProcessorEngine(upload_session)
        result = processor.process_csv_file(upload_session.file_path)
        
        # 結果更新
        if result['success']:
            upload_session.status = 'PROCESSED'
        else:
            upload_session.status = 'ERROR'
            upload_session.error_details = {
                'processing_errors': result.get('errors', [])
            }
        
        upload_session.save()
        
        return result
        
    except Exception as e:
        # エラー処理
        upload_session = CSVUploadSession.objects.get(id=upload_session_id)
        upload_session.status = 'ERROR'
        upload_session.error_details = {
            'general_error': str(e)
        }
        upload_session.save()
        
        return {
            'success': False,
            'errors': [str(e)]
        }
```

### 4.2 工程管理API
```python
# views/process_management_api.py  
from rest_framework.viewsets import ModelViewSet
from rest_framework.decorators import action
from rest_framework.response import Response
from django.db.models import Q
from ..models import ProcessRecord
from ..serializers import ProcessRecordSerializer

class ProcessRecordViewSet(ModelViewSet):
    queryset = ProcessRecord.objects.all()
    serializer_class = ProcessRecordSerializer
    
    def get_queryset(self):
        """クエリセット取得"""
        queryset = super().get_queryset()
        
        # 検索フィルター
        search = self.request.query_params.get('search', '')
        if search:
            queryset = queryset.filter(
                Q(reception_no__icontains=search) |
                Q(site_name__icontains=search) |
                Q(product_name__icontains=search)
            )
        
        # ステータスフィルター
        status_filter = self.request.query_params.get('status', '')
        if status_filter and status_filter != 'all':
            # JSON フィールド内検索
            queryset = queryset.extra(
                where=["JSON_EXTRACT(process_details, '$.*[*].status') LIKE %s"],
                params=[f'%{status_filter}%']
            )
        
        return queryset.order_by('-created_at')
    
    @action(detail=False, methods=['get'])
    def dashboard_summary(self, request):
        """ダッシュボード用サマリー"""
        total_records = ProcessRecord.objects.count()
        
        # ステータス別集計（簡略化）
        records = ProcessRecord.objects.all()
        status_counts = {
            'completed': 0,
            'in_progress': 0,
            'problem': 0,
            'pending': 0,
            'not_started': 0
        }
        
        for record in records:
            for process_name, process_info in record.process_details.items():
                status = process_info.get('status', 'not_started')
                if status in status_counts:
                    status_counts[status] += 1
        
        return Response({
            'total_records': total_records,
            'status_summary': status_counts,
            'recent_uploads': CSVUploadSession.objects.filter(
                status='PROCESSED'
            ).order_by('-upload_timestamp')[:5].values(
                'filename', 'upload_timestamp', 'processed_records'
            )
        })
    
    @action(detail=True, methods=['put'])
    def update_process_status(self, request, pk=None):
        """工程ステータス更新"""
        record = self.get_object()
        process_key = request.data.get('process_key')
        new_status = request.data.get('status')
        notes = request.data.get('notes', '')
        
        if process_key not in record.process_details:
            return Response({
                'success': False,
                'error': '指定された工程が見つかりません'
            }, status=400)
        
        # ステータス更新
        record.process_details[process_key]['status'] = new_status
        record.process_details[process_key]['notes'] = notes
        
        # 完了時は現在時刻を設定
        if new_status == 'completed':
            from datetime import datetime
            record.process_details[process_key]['completed_datetime'] = datetime.now().isoformat()
        
        record.save()
        
        return Response({
            'success': True,
            'updated_process': record.process_details[process_key]
        })
```

---

## 5. 統合・展開計画

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"id": "1", "content": "\u753b\u50cf\u306e\u5de5\u7a0b\u7ba1\u7406\u8868\u69cb\u9020\u3092\u8a73\u7d30\u5206\u6790\u3057\u3066CSV\u30b9\u30ad\u30fc\u30de\u3092\u8a2d\u8a08", "status": "completed"}, {"id": "2", "content": "CSV\u30a2\u30c3\u30d7\u30ed\u30fc\u30c9\u30fb\u30d1\u30fc\u30b9\u6a5f\u80fd\u306e\u5b9f\u88c5\u8a2d\u8a08", "status": "completed"}, {"id": "3", "content": "\u52d5\u7684\u5de5\u7a0b\u7ba1\u7406\u8868\u751f\u6210\u30b7\u30b9\u30c6\u30e0\u306e\u8a2d\u8a08", "status": "completed"}, {"id": "4", "content": "\u30ea\u30a2\u30eb\u30bf\u30a4\u30e0\u66f4\u65b0\u30fb\u8272\u5206\u3051\u8868\u793a\u6a5f\u80fd\u306e\u8a2d\u8a08", "status": "completed"}, {"id": "5", "content": "\u65e2\u5b58\u30b7\u30b9\u30c6\u30e0\u3068\u306e\u7d71\u5408API\u8a2d\u8a08", "status": "completed"}]