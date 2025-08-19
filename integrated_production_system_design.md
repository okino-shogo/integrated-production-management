# 🏭 統合生産管理システム設計書
## 工程管理システム統合による製造現場DX実現

---

## 1. システム統合概要

### 1.1 統合目標
既存の生産管理システムメニュー構造に、詳細工程管理システムを完全統合し、製造現場の全工程をリアルタイムで管理・可視化する統合システムを構築。

### 1.2 現状分析

#### 🔍 既存システム構造
```yaml
生産管理システム:
  在庫管理:
    - 在庫照会
    - 入出庫履歴
    - 出庫予定
    - 入庫処置
    - 出庫処理
  生産管理:
    - 生産計画
    - 使用部品
    - 材料引当
    - 作業進捗
  品質管理:
    - 工程内検査
    - 受入検査
    - マスター作成
  設備管理:
    - 始業点検
    - 点検履歴
    - マスター作成
```

#### 🎯 統合対象工程システム
```yaml
詳細工程管理:
  受付管理:
    - 受付No.: 24112, 25559, 25506...
    - 追加No.: 15, 200, 39...
  工程分類:
    - 基本工程: Vカット, ラッピング
    - 加工工程: 基材切り合わせ, 化粧鋼板加工
    - 仕上工程: スリット, モルダー, 後加工, 梱包
  進捗状態:
    - 完了: 緑色表示 (✅)
    - 進行中: 青色表示 (🔄)
    - 問題/遅延: 赤色表示 (🚨)
    - 待機: 黄色表示 (⏳)
```

---

## 2. 統合システム設計

### 2.1 新メニュー構造

#### 🗂️ 統合後システムメニュー
```yaml
統合生産管理システム:
  📊 トップページ:
    - 工程ダッシュボード
    - 進捗サマリー
    - アラート一覧
    
  📦 在庫管理:
    - 在庫照会
    - 入出庫履歴
    - 出庫予定
    - 入庫処置
    - 出庫処理
    
  🏭 生産管理:
    - 生産計画
    - 使用部品
    - 材料引当
    - 作業進捗
    - 📋 詳細工程管理 (NEW)
      - 受付管理
      - 工程進捗一覧
      - 工程別詳細表示
      - リアルタイム監視
    
  ✅ 品質管理:
    - 工程内検査
    - 受入検査
    - マスター作成
    - 📋 工程品質連携 (ENHANCED)
      - 工程別品質チェック
      - 品質問題追跡
    
  🔧 設備管理:
    - 始業点検
    - 点検履歴
    - マスター作成
    - 📋 設備稼働連携 (ENHANCED)
      - 工程別設備状況
      - 設備効率分析
```

### 2.2 データモデル統合設計

#### 🗄️ コアエンティティ設計

```python
# models/integrated_production.py

class ReceptionOrder(models.Model):
    """受付オーダー管理"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 受付情報
    reception_no = models.CharField(max_length=10, unique=True)  # 24112, 25559等
    additional_no = models.CharField(max_length=10, blank=True)  # 追加番号
    
    # オーダー詳細
    project_name = models.CharField(max_length=200)  # 工程名
    site_name = models.CharField(max_length=200)     # 現場名
    product_name = models.CharField(max_length=100)  # 品名
    
    # 製作情報
    manufacturer = models.CharField(max_length=50)   # 製作担当
    quantity = models.DecimalField(max_digits=10, decimal_places=2)
    
    # データ更新
    last_data_update = models.CharField(max_length=50, blank=True)
    additional_content = models.TextField(blank=True)  # 追加内容
    
    # メタデータ
    status = models.CharField(max_length=20, choices=[
        ('RECEIVED', '受付済み'),
        ('IN_PROGRESS', '製作中'),
        ('COMPLETED', '完了'),
        ('CANCELLED', 'キャンセル')
    ], default='RECEIVED')
    
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

class ProcessType(models.Model):
    """工程種別マスター"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    code = models.CharField(max_length=20, unique=True)
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    
    # 工程カテゴリ
    category = models.CharField(max_length=20, choices=[
        ('CUT', 'カット系'),
        ('PROCESSING', '加工系'), 
        ('COATING', '化粧系'),
        ('FINISHING', '仕上げ系'),
        ('PACKAGING', '梱包系')
    ])
    
    # 工程順序
    sequence_order = models.IntegerField(default=0)
    
    # 品質チェックポイント
    requires_quality_check = models.BooleanField(default=False)
    quality_check_items = models.JSONField(default=list)
    
    # 設備要件
    required_equipment = models.JSONField(default=list)
    estimated_duration = models.DurationField(null=True, blank=True)
    
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

class ProductionProcess(models.Model):
    """生産工程実行"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 関連
    reception_order = models.ForeignKey(ReceptionOrder, on_delete=models.CASCADE)
    process_type = models.ForeignKey(ProcessType, on_delete=models.CASCADE)
    
    # 工程詳細
    process_name = models.CharField(max_length=200)  # "基材切り合わせ27*920*1800 1枚"等
    specification = models.TextField(blank=True)     # 詳細仕様
    
    # 数量管理
    planned_quantity = models.DecimalField(max_digits=10, decimal_places=2)
    completed_quantity = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    
    # スケジュール
    planned_start = models.DateTimeField(null=True, blank=True)
    planned_end = models.DateTimeField(null=True, blank=True)
    actual_start = models.DateTimeField(null=True, blank=True)
    actual_end = models.DateTimeField(null=True, blank=True)
    
    # 進捗状況
    status = models.CharField(max_length=20, choices=[
        ('PENDING', '未着手'),      # 白色
        ('READY', '準備完了'),      # 薄青色
        ('IN_PROGRESS', '実行中'),   # 青色
        ('ON_HOLD', '一時停止'),    # 黄色
        ('COMPLETED', '完了'),      # 緑色
        ('DELAYED', '遅延'),        # オレンジ色
        ('PROBLEM', '問題発生'),     # 赤色
        ('CANCELLED', 'キャンセル')  # グレー色
    ], default='PENDING')
    
    progress_percent = models.IntegerField(default=0)
    
    # 担当者・設備
    assigned_operator = models.ForeignKey('auth.User', on_delete=models.SET_NULL, 
                                        null=True, blank=True)
    assigned_equipment = models.CharField(max_length=100, blank=True)
    
    # 品質情報
    quality_status = models.CharField(max_length=20, choices=[
        ('PENDING', '未検査'),
        ('PASSED', '合格'),
        ('FAILED', '不合格'),
        ('REWORK', '再作業')
    ], default='PENDING')
    
    # 問題・備考
    issues = models.TextField(blank=True)
    notes = models.TextField(blank=True)
    
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

class ProcessDependency(models.Model):
    """工程依存関係"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    predecessor = models.ForeignKey(ProductionProcess, 
                                  on_delete=models.CASCADE,
                                  related_name='successor_dependencies')
    successor = models.ForeignKey(ProductionProcess, 
                                on_delete=models.CASCADE,
                                related_name='predecessor_dependencies')
    
    dependency_type = models.CharField(max_length=20, choices=[
        ('FINISH_TO_START', '完了→開始'),
        ('PARTIAL_FINISH', '部分完了→開始'),
        ('PARALLEL', '並行実行可能')
    ], default='FINISH_TO_START')

class ProcessStatusLog(models.Model):
    """工程状況履歴"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    process = models.ForeignKey(ProductionProcess, on_delete=models.CASCADE)
    
    # 状況記録
    timestamp = models.DateTimeField(auto_now_add=True)
    previous_status = models.CharField(max_length=20)
    new_status = models.CharField(max_length=20)
    progress_percent = models.IntegerField()
    completed_quantity = models.DecimalField(max_digits=10, decimal_places=2)
    
    # 作業者・備考
    operator = models.ForeignKey('auth.User', on_delete=models.SET_NULL, 
                               null=True, blank=True)
    notes = models.TextField(blank=True)
    
    # 問題・遅延理由
    delay_reason = models.CharField(max_length=100, blank=True)
    issue_description = models.TextField(blank=True)
    
    # 品質情報
    quality_check_result = models.CharField(max_length=20, blank=True)
    quality_notes = models.TextField(blank=True)
```

### 2.3 UI/UX統合設計

#### 🎨 工程ダッシュボード設計

```typescript
// components/ProductionDashboard.tsx
interface ProcessStatus {
  receptionNo: string;
  additionalNo?: string;
  projectName: string;
  siteName: string;
  productName: string;
  processes: {
    vcut: ProcessState;
    wrapping: ProcessState;
    materialCut: ProcessState;
    decorativeSteel: ProcessState;
    slit: ProcessState;
    molding: ProcessState;
    finishing: ProcessState;
    packaging: ProcessState;
  };
}

interface ProcessState {
  status: 'pending' | 'ready' | 'in_progress' | 'on_hold' | 'completed' | 'delayed' | 'problem';
  progressPercent: number;
  scheduledDate?: string;
  completedDate?: string;
  operator?: string;
  notes?: string;
}

const ProductionDashboard: React.FC = () => {
  return (
    <div className="production-dashboard">
      {/* ヘッダーサマリー */}
      <div className="dashboard-summary">
        <StatCard title="総受付件数" value={156} icon="📋" />
        <StatCard title="実行中" value={45} status="in-progress" icon="🔄" />
        <StatCard title="完了" value={89} status="completed" icon="✅" />
        <StatCard title="問題発生" value={3} status="problem" icon="🚨" />
      </div>
      
      {/* メイン工程表 */}
      <ProcessTable />
      
      {/* アラート一覧 */}
      <AlertsList />
    </div>
  );
};

const ProcessTable: React.FC = () => {
  return (
    <div className="process-table-container">
      <table className="process-table">
        <thead>
          <tr>
            <th>受付No.</th>
            <th>追加No.</th>
            <th>工程</th>
            <th>現場名</th>
            <th>品名</th>
            <th>Vカット</th>
            <th>ラッピング</th>
            <th>基材カット</th>
            <th>化粧鋼板</th>
            <th>スリット</th>
            <th>モルダー</th>
            <th>後加工</th>
            <th>梱包</th>
            <th>アクション</th>
          </tr>
        </thead>
        <tbody>
          {orders.map(order => (
            <ProcessRow key={order.id} order={order} />
          ))}
        </tbody>
      </table>
    </div>
  );
};

const ProcessRow: React.FC<{order: ProcessStatus}> = ({ order }) => {
  return (
    <tr className="process-row">
      <td className="reception-no">{order.receptionNo}</td>
      <td className="additional-no">{order.additionalNo}</td>
      <td className="project-name">{order.projectName}</td>
      <td className="site-name">{order.siteName}</td>
      <td className="product-name">{order.productName}</td>
      
      {/* 各工程のステータスセル */}
      <ProcessStatusCell process={order.processes.vcut} />
      <ProcessStatusCell process={order.processes.wrapping} />
      <ProcessStatusCell process={order.processes.materialCut} />
      <ProcessStatusCell process={order.processes.decorativeSteel} />
      <ProcessStatusCell process={order.processes.slit} />
      <ProcessStatusCell process={order.processes.molding} />
      <ProcessStatusCell process={order.processes.finishing} />
      <ProcessStatusCell process={order.processes.packaging} />
      
      <td className="actions">
        <ActionButtons order={order} />
      </td>
    </tr>
  );
};

const ProcessStatusCell: React.FC<{process: ProcessState}> = ({ process }) => {
  const getStatusColor = (status: string) => {
    const colors = {
      pending: '#f8f9fa',      // 白色
      ready: '#e3f2fd',        // 薄青色
      in_progress: '#1976d2',   // 青色
      on_hold: '#fff3e0',      // 黄色
      completed: '#4caf50',     // 緑色
      delayed: '#ff9800',       // オレンジ色
      problem: '#f44336'        // 赤色
    };
    return colors[status] || colors.pending;
  };

  return (
    <td 
      className={`process-status status-${process.status}`}
      style={{ backgroundColor: getStatusColor(process.status) }}
      title={`進捗: ${process.progressPercent}%`}
    >
      <div className="status-content">
        <div className="status-indicator">
          {process.status === 'completed' && '✅'}
          {process.status === 'in_progress' && '🔄'}
          {process.status === 'problem' && '🚨'}
          {process.status === 'on_hold' && '⏳'}
        </div>
        <div className="progress-info">
          <div className="progress-percent">{process.progressPercent}%</div>
          {process.completedDate && (
            <div className="completed-date">{process.completedDate}</div>
          )}
        </div>
      </div>
    </td>
  );
};
```

#### 📱 詳細工程管理画面

```typescript
// components/ProcessDetail.tsx
const ProcessDetailView: React.FC<{processId: string}> = ({ processId }) => {
  return (
    <div className="process-detail-view">
      {/* ブレッドクラム */}
      <Breadcrumb>
        <Breadcrumb.Item href="/production">生産管理</Breadcrumb.Item>
        <Breadcrumb.Item href="/production/processes">詳細工程管理</Breadcrumb.Item>
        <Breadcrumb.Item active>工程詳細</Breadcrumb.Item>
      </Breadcrumb>
      
      {/* 工程ヘッダー */}
      <ProcessHeader process={process} />
      
      {/* タブコンテンツ */}
      <Tabs defaultActiveKey="overview">
        <Tab eventKey="overview" title="概要">
          <ProcessOverview process={process} />
        </Tab>
        <Tab eventKey="progress" title="進捗管理">
          <ProgressManagement process={process} />
        </Tab>
        <Tab eventKey="quality" title="品質管理">
          <QualityManagement process={process} />
        </Tab>
        <Tab eventKey="resources" title="リソース">
          <ResourceManagement process={process} />
        </Tab>
        <Tab eventKey="history" title="履歴">
          <ProcessHistory process={process} />
        </Tab>
      </Tabs>
    </div>
  );
};

const ProgressManagement: React.FC<{process: ProductionProcess}> = ({ process }) => {
  return (
    <div className="progress-management">
      {/* 進捗更新フォーム */}
      <Card className="progress-update-form">
        <Card.Header>進捗更新</Card.Header>
        <Card.Body>
          <Form>
            <Row>
              <Col md={4}>
                <Form.Group>
                  <Form.Label>進捗率</Form.Label>
                  <Form.Range 
                    min={0} 
                    max={100} 
                    value={process.progressPercent}
                    onChange={handleProgressChange}
                  />
                  <div className="progress-value">{process.progressPercent}%</div>
                </Form.Group>
              </Col>
              <Col md={4}>
                <Form.Group>
                  <Form.Label>完了数量</Form.Label>
                  <Form.Control 
                    type="number" 
                    value={process.completedQuantity}
                    max={process.plannedQuantity}
                    onChange={handleQuantityChange}
                  />
                </Form.Group>
              </Col>
              <Col md={4}>
                <Form.Group>
                  <Form.Label>ステータス</Form.Label>
                  <Form.Select 
                    value={process.status}
                    onChange={handleStatusChange}
                  >
                    <option value="pending">未着手</option>
                    <option value="ready">準備完了</option>
                    <option value="in_progress">実行中</option>
                    <option value="on_hold">一時停止</option>
                    <option value="completed">完了</option>
                    <option value="problem">問題発生</option>
                  </Form.Select>
                </Form.Group>
              </Col>
            </Row>
            <Form.Group className="mt-3">
              <Form.Label>備考</Form.Label>
              <Form.Control 
                as="textarea" 
                rows={3}
                value={process.notes}
                onChange={handleNotesChange}
              />
            </Form.Group>
            <div className="form-actions mt-3">
              <Button variant="primary" onClick={handleSave}>
                更新保存
              </Button>
              <Button variant="secondary" onClick={handleReset}>
                リセット
              </Button>
            </div>
          </Form>
        </Card.Body>
      </Card>
      
      {/* 進捗グラフ */}
      <Card className="mt-4">
        <Card.Header>進捗推移</Card.Header>
        <Card.Body>
          <ProgressChart processId={process.id} />
        </Card.Body>
      </Card>
    </div>
  );
};
```

---

## 3. API設計

### 3.1 RESTful API エンドポイント

```python
# urls/integrated_production_api.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'reception-orders', views.ReceptionOrderViewSet)
router.register(r'process-types', views.ProcessTypeViewSet)
router.register(r'production-processes', views.ProductionProcessViewSet)
router.register(r'process-logs', views.ProcessStatusLogViewSet)

urlpatterns = [
    path('api/integrated-production/', include(router.urls)),
    
    # ダッシュボード系
    path('api/dashboard/production-overview/', 
         views.ProductionOverviewView.as_view()),
    path('api/dashboard/process-status/', 
         views.ProcessStatusDashboardView.as_view()),
    path('api/dashboard/alerts/', 
         views.ProductionAlertsView.as_view()),
    
    # 工程管理系
    path('api/processes/bulk-update/', 
         views.BulkProcessUpdateView.as_view()),
    path('api/processes/<uuid:process_id>/update-progress/', 
         views.UpdateProcessProgressView.as_view()),
    path('api/processes/<uuid:process_id>/change-status/', 
         views.ChangeProcessStatusView.as_view()),
    
    # 統計・分析系
    path('api/analytics/process-efficiency/', 
         views.ProcessEfficiencyView.as_view()),
    path('api/analytics/bottleneck-analysis/', 
         views.BottleneckAnalysisView.as_view()),
    
    # 品質連携系
    path('api/quality-integration/process-quality/', 
         views.ProcessQualityView.as_view()),
    path('api/quality-integration/quality-alerts/', 
         views.QualityAlertsView.as_view()),
]
```

### 3.2 主要API仕様

```json
// GET /api/dashboard/production-overview/
{
  "summary": {
    "total_orders": 156,
    "in_progress_orders": 45,
    "completed_orders": 89,
    "problem_orders": 3,
    "total_processes": 1248,
    "completed_processes": 712,
    "efficiency_rate": 89.5
  },
  "process_breakdown": {
    "vcut": {"total": 156, "completed": 134, "in_progress": 18, "problem": 4},
    "wrapping": {"total": 156, "completed": 125, "in_progress": 22, "problem": 9},
    "material_cut": {"total": 156, "completed": 118, "in_progress": 28, "problem": 10},
    // ... 他工程
  },
  "recent_alerts": [
    {
      "id": "alert_001",
      "type": "delay",
      "process_id": "proc_123",
      "message": "化粧鋼板加工が予定より2時間遅延",
      "severity": "warning",
      "created_at": "2024-08-19T14:30:00Z"
    }
  ]
}

// PUT /api/processes/{id}/update-progress/
{
  "progress_percent": 75,
  "completed_quantity": 7.5,
  "status": "in_progress",
  "notes": "順調に進捗。品質チェック完了。",
  "operator_id": "user_123",
  "quality_status": "passed"
}

// POST /api/processes/bulk-update/
{
  "updates": [
    {
      "process_id": "proc_001",
      "status": "completed",
      "progress_percent": 100,
      "completed_quantity": 10,
      "quality_status": "passed"
    },
    {
      "process_id": "proc_002", 
      "status": "problem",
      "progress_percent": 60,
      "issue_description": "設備故障により一時停止"
    }
  ]
}
```

---

## 4. システム統合実装

### 4.1 Django Settings統合

```python
# settings/integrated_production.py
INSTALLED_APPS = [
    # 既存アプリ
    'inventory',           # 在庫管理
    'production',          # 生産管理
    'quality',            # 品質管理
    'equipment',          # 設備管理
    
    # 新規統合アプリ
    'integrated_production',  # 統合生産管理
    'process_management',    # 工程管理
    'dashboard',            # ダッシュボード
    
    # サポートアプリ
    'rest_framework',
    'channels',            # WebSocket for real-time
    'django_celery_beat',  # 定期タスク
    'django_filters',
]

# WebSocket設定
ASGI_APPLICATION = 'config.asgi.application'
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {
            "hosts": [('127.0.0.1', 6379)],
        },
    },
}

# Celery設定（バッチ処理用）
CELERY_BEAT_SCHEDULE = {
    'update-process-status': {
        'task': 'integrated_production.tasks.update_process_status',
        'schedule': 60.0,  # 1分ごと
    },
    'check-process-delays': {
        'task': 'integrated_production.tasks.check_process_delays',
        'schedule': 300.0,  # 5分ごと
    },
}
```

### 4.2 リアルタイム更新システム

```python
# consumers.py
from channels.generic.websocket import AsyncWebsocketConsumer
import json

class ProcessStatusConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.room_name = 'process_status'
        self.room_group_name = f'process_status_{self.room_name}'
        
        await self.channel_layer.group_add(
            self.room_group_name,
            self.channel_name
        )
        await self.accept()
    
    async def disconnect(self, close_code):
        await self.channel_layer.group_discard(
            self.room_group_name,
            self.channel_name
        )
    
    async def receive(self, text_data):
        data = json.loads(text_data)
        message_type = data['type']
        
        if message_type == 'subscribe_process':
            # 特定工程の更新を購読
            process_id = data['process_id']
            await self.channel_layer.group_add(
                f'process_{process_id}',
                self.channel_name
            )
    
    # グループメッセージハンドラー
    async def process_status_update(self, event):
        await self.send(text_data=json.dumps({
            'type': 'status_update',
            'process_id': event['process_id'],
            'status': event['status'],
            'progress': event['progress'],
            'timestamp': event['timestamp']
        }))
    
    async def process_alert(self, event):
        await self.send(text_data=json.dumps({
            'type': 'alert',
            'alert_type': event['alert_type'],
            'message': event['message'],
            'process_id': event['process_id'],
            'severity': event['severity']
        }))

# tasks.py (Celery)
from celery import shared_task
from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

@shared_task
def update_process_status():
    """工程状況の定期更新"""
    channel_layer = get_channel_layer()
    
    # 進行中の工程をチェック
    in_progress_processes = ProductionProcess.objects.filter(
        status='IN_PROGRESS'
    )
    
    for process in in_progress_processes:
        # 遅延チェック
        if process.is_delayed():
            async_to_sync(channel_layer.group_send)(
                'process_status',
                {
                    'type': 'process_alert',
                    'alert_type': 'delay',
                    'message': f'{process.process_name}が遅延しています',
                    'process_id': str(process.id),
                    'severity': 'warning'
                }
            )
        
        # 進捗更新通知
        async_to_sync(channel_layer.group_send)(
            f'process_{process.id}',
            {
                'type': 'process_status_update',
                'process_id': str(process.id),
                'status': process.status,
                'progress': process.progress_percent,
                'timestamp': process.updated_at.isoformat()
            }
        )

@shared_task 
def generate_daily_report():
    """日次生産レポート生成"""
    from datetime import date
    from .reports import ProductionReportGenerator
    
    today = date.today()
    generator = ProductionReportGenerator()
    report = generator.generate_daily_report(today)
    
    # メール送信やファイル保存など
    return f"Daily report generated for {today}"
```

---

## 5. 品質・設備管理統合

### 5.1 品質管理連携

```python
# quality/models.py への拡張
class ProcessQualityCheck(models.Model):
    """工程品質チェック"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 関連工程
    production_process = models.ForeignKey('integrated_production.ProductionProcess',
                                         on_delete=models.CASCADE)
    
    # 検査項目
    check_item = models.CharField(max_length=100)
    specification = models.TextField()  # 仕様・基準
    
    # 検査結果
    measured_value = models.CharField(max_length=100, blank=True)
    judgment = models.CharField(max_length=10, choices=[
        ('PASS', '合格'),
        ('FAIL', '不合格'),
        ('PENDING', '未実施')
    ], default='PENDING')
    
    # 検査者・日時
    inspector = models.ForeignKey('auth.User', on_delete=models.SET_NULL, 
                                null=True, blank=True)
    inspected_at = models.DateTimeField(null=True, blank=True)
    
    # 不具合時の対応
    corrective_action = models.TextField(blank=True)
    rework_required = models.BooleanField(default=False)
    
    def save(self, *args, **kwargs):
        super().save(*args, **kwargs)
        # 工程の品質ステータスを更新
        self.production_process.update_quality_status()
```

### 5.2 設備管理連携

```python
# equipment/models.py への拡張  
class ProcessEquipmentUsage(models.Model):
    """工程設備使用記録"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 関連
    production_process = models.ForeignKey('integrated_production.ProductionProcess',
                                         on_delete=models.CASCADE)
    equipment = models.ForeignKey('equipment.Equipment', on_delete=models.CASCADE)
    
    # 使用時間
    start_time = models.DateTimeField()
    end_time = models.DateTimeField(null=True, blank=True)
    planned_duration = models.DurationField()
    actual_duration = models.DurationField(null=True, blank=True)
    
    # 稼働状況
    utilization_rate = models.DecimalField(max_digits=5, decimal_places=2, 
                                         null=True, blank=True)
    efficiency_rate = models.DecimalField(max_digits=5, decimal_places=2,
                                        null=True, blank=True)
    
    # 問題記録
    downtime_reason = models.CharField(max_length=200, blank=True)
    maintenance_required = models.BooleanField(default=False)
    
    created_at = models.DateTimeField(auto_now_add=True)
```

---

## 6. 分析・レポート機能

### 6.1 KPI監視システム

```python
# analytics/models.py
class ProductionKPI(models.Model):
    """生産KPI"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 期間
    date = models.DateField()
    shift = models.CharField(max_length=10, choices=[
        ('DAY', '日勤'),
        ('NIGHT', '夜勤'),
        ('ALL', '全体')
    ], default='ALL')
    
    # 生産性指標
    total_orders = models.IntegerField(default=0)
    completed_orders = models.IntegerField(default=0)
    completion_rate = models.DecimalField(max_digits=5, decimal_places=2)
    
    # 効率性指標
    total_processes = models.IntegerField(default=0)
    on_time_processes = models.IntegerField(default=0)
    delayed_processes = models.IntegerField(default=0)
    on_time_delivery_rate = models.DecimalField(max_digits=5, decimal_places=2)
    
    # 品質指標
    quality_pass_rate = models.DecimalField(max_digits=5, decimal_places=2)
    rework_rate = models.DecimalField(max_digits=5, decimal_places=2)
    
    # 設備稼働率
    equipment_utilization = models.DecimalField(max_digits=5, decimal_places=2)
    
    created_at = models.DateTimeField(auto_now_add=True)

# analytics/views.py
class ProductionAnalyticsView(APIView):
    def get(self, request):
        # 期間指定
        start_date = request.query_params.get('start_date')
        end_date = request.query_params.get('end_date')
        
        # 工程別効率分析
        process_efficiency = self.calculate_process_efficiency(start_date, end_date)
        
        # ボトルネック分析
        bottlenecks = self.identify_bottlenecks(start_date, end_date)
        
        # 品質傾向分析
        quality_trends = self.analyze_quality_trends(start_date, end_date)
        
        return Response({
            'process_efficiency': process_efficiency,
            'bottlenecks': bottlenecks,
            'quality_trends': quality_trends
        })
    
    def calculate_process_efficiency(self, start_date, end_date):
        """工程別効率計算"""
        process_types = ProcessType.objects.all()
        efficiency_data = []
        
        for process_type in process_types:
            processes = ProductionProcess.objects.filter(
                process_type=process_type,
                created_at__range=[start_date, end_date]
            )
            
            total_planned_duration = sum(
                (p.planned_end - p.planned_start).total_seconds() 
                for p in processes if p.planned_end and p.planned_start
            )
            
            total_actual_duration = sum(
                (p.actual_end - p.actual_start).total_seconds()
                for p in processes if p.actual_end and p.actual_start
            )
            
            efficiency = (total_planned_duration / total_actual_duration * 100) if total_actual_duration > 0 else 0
            
            efficiency_data.append({
                'process_name': process_type.name,
                'efficiency_rate': round(efficiency, 2),
                'total_processes': processes.count(),
                'completed_processes': processes.filter(status='COMPLETED').count()
            })
        
        return efficiency_data
```

---

## 7. 実装計画

### 7.1 Phase別実装ロードマップ

#### 📅 Phase 1: コアシステム統合 (4週間)
- [ ] データモデル統合実装
- [ ] 基本API開発 
- [ ] 既存システム連携
- [ ] ダッシュボード基本機能

#### 📅 Phase 2: UI/UX統合 (3週間)  
- [ ] 統合メニューシステム
- [ ] 工程管理画面実装
- [ ] リアルタイム更新システム
- [ ] モバイルレスポンシブ対応

#### 📅 Phase 3: 高度機能 (3週間)
- [ ] 品質・設備管理連携
- [ ] 分析・レポート機能
- [ ] アラート・通知システム
- [ ] バッチ処理最適化

#### 📅 Phase 4: 運用・最適化 (2週間)
- [ ] パフォーマンス最適化
- [ ] セキュリティ強化
- [ ] ユーザー研修・ドキュメント
- [ ] 本番環境デプロイ

### 7.2 技術的検証項目

#### 🔧 パフォーマンス検証
- [ ] 大量データ処理性能 (10万件以上のレコード)
- [ ] リアルタイム更新レスポンス (<100ms)
- [ ] 同時アクセス処理 (100ユーザー)
- [ ] データベースクエリ最適化

#### 🛡️ セキュリティ検証
- [ ] 認証・認可システム統合
- [ ] データアクセス権限制御
- [ ] API セキュリティ
- [ ] 監査ログ完全性

---

## 8. 期待効果・ROI

### 8.1 定量的効果

#### 📊 生産性向上
- **工程管理効率**: 40% 向上
- **データ入力時間**: 60% 削減  
- **進捗確認時間**: 80% 削減
- **レポート作成時間**: 90% 削減

#### 📈 品質向上
- **工程品質可視性**: リアルタイム 100% 可視化
- **品質問題早期発見**: 75% 改善
- **手戻り作業**: 30% 削減
- **品質データトレーサビリティ**: 100% 確保

#### ⚡ 運用効率化
- **設備稼働率**: 15% 向上
- **在庫回転率**: 20% 改善
- **納期遵守率**: 95% 以上維持
- **人員配置最適化**: 10% 効率化

### 8.2 定性的効果

#### 🎯 経営効果
- **リアルタイム経営判断**: データドリブンな意思決定
- **客先対応力向上**: 進捗状況の即座回答
- **コンプライアンス強化**: 完全な作業履歴管理
- **競争力向上**: デジタル化による差別化

#### 👥 現場効果  
- **作業員満足度**: 直感的UI/UXによる作業性向上
- **情報共有円滑化**: リアルタイム情報共有
- **スキル標準化**: 作業手順の統一化
- **安全性向上**: 問題の早期発見・対処

---

## 📋 実装チェックリスト

### Phase 1: システム基盤
- [ ] ReceptionOrder モデル実装
- [ ] ProcessType マスター実装
- [ ] ProductionProcess モデル実装
- [ ] ProcessDependency 関係実装
- [ ] ProcessStatusLog 履歴実装
- [ ] 基本CRUD API 実装
- [ ] 既存システム連携API
- [ ] 認証・認可統合

### Phase 2: UI実装
- [ ] 統合メニュー構造実装
- [ ] ProductionDashboard 実装
- [ ] ProcessTable コンポーネント
- [ ] ProcessDetail 詳細画面
- [ ] ProgressManagement 機能
- [ ] リアルタイムWebSocket実装
- [ ] モバイルレスポンシブ対応

### Phase 3: 統合機能
- [ ] ProcessQualityCheck 品質連携
- [ ] ProcessEquipmentUsage 設備連携
- [ ] アラート・通知システム
- [ ] バッチ処理 (Celery) 実装
- [ ] KPI計算・分析機能
- [ ] レポート自動生成

### Phase 4: 運用準備
- [ ] パフォーマンス最適化
- [ ] セキュリティ監査
- [ ] ユーザーマニュアル作成
- [ ] 運用手順書作成
- [ ] 本番環境構築
- [ ] データ移行計画
- [ ] ユーザー研修計画

---

## 🚀 次のアクション

1. **ステークホルダー合意**: 統合仕様の最終確認・承認
2. **技術検証**: プロトタイプ開発による実現可能性検証  
3. **詳細設計**: データベース設計・API仕様書の詳細化
4. **開発環境準備**: CI/CD パイプライン・テスト環境構築
5. **Phase 1 開発開始**: データモデル統合から段階的実装

この統合設計により、製造現場のデジタル化を実現し、生産性・品質・効率性の大幅向上を達成できます。