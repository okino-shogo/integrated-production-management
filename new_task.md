# 🏭 生産管理タスクシステム設計書

## 1. システム概要

### 1.1 目的と背景
Open MESプロジェクトに統合される**生産タスク管理システム**の設計。製造現場での作業指示、進捗管理、品質確認を統合的に管理し、リアルタイムな生産状況の可視化を実現。

### 1.2 システム範囲
- **作業指示管理**: 生産計画からの自動タスク生成
- **進捗トラッキング**: リアルタイム作業状況監視
- **品質統合**: 検査タスクとの連携
- **リソース管理**: 設備・人員の最適配置
- **モバイル対応**: 現場作業者向けUI

## 2. 要件定義

### 2.1 機能要件

#### 🎯 コア機能
1. **タスク生成・管理**
   - 生産計画からの自動タスク生成
   - 手動タスク作成・編集
   - 優先度・期限管理
   - 依存関係設定

2. **進捗管理**
   - リアルタイム状況更新
   - 作業時間計測
   - 遅延アラート
   - 完了率可視化

3. **品質統合**
   - 検査タスク連携
   - 品質チェックポイント
   - 不具合報告・対処

4. **リソース最適化**
   - 作業者アサイン
   - 設備スケジューリング
   - 負荷分散

#### 📱 モバイル機能
1. **現場作業UI**
   - QRコード読取り
   - 音声入力対応
   - オフライン同期
   - 写真添付機能

### 2.2 非機能要件

#### 🔧 パフォーマンス
- **応答時間**: <200ms (API)、<1s (UI)
- **同時接続**: 500ユーザー
- **データ容量**: 10万タスク/月
- **可用性**: 99.9% (製造時間中)

#### 🛡️ セキュリティ
- **認証**: 既存MESユーザー統合
- **認可**: ロールベースアクセス制御
- **監査**: 作業履歴完全トレーサビリティ
- **暗号化**: 通信・保存データTLS/AES256

## 3. システム設計

### 3.1 アーキテクチャ概要

```mermaid
graph TB
    A[Frontend React] --> B[Django REST API]
    B --> C[Task Engine]
    B --> D[Progress Tracker]
    B --> E[Quality Integration]
    
    C --> F[PostgreSQL]
    D --> G[Redis Cache]
    E --> H[Audit Log]
    
    I[Mobile App] --> B
    J[External Systems] --> K[Integration Layer]
    K --> B
```

### 3.2 データベース設計

#### 🗄️ メインモデル

```python
# models/task.py
class TaskTemplate(models.Model):
    """タスクテンプレート - 標準作業定義"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    name = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    estimated_duration = models.DurationField()
    skill_requirements = models.JSONField(default=dict)
    equipment_requirements = models.JSONField(default=dict)
    quality_checkpoints = models.JSONField(default=list)
    
    # プロセス定義
    process_type = models.CharField(max_length=50, choices=[
        ('SETUP', '段取り'),
        ('PRODUCTION', '生産'),
        ('INSPECTION', '検査'),
        ('MAINTENANCE', '保守'),
        ('CLEANUP', '清掃')
    ])
    
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_active = models.BooleanField(default=True)

class ProductionTask(models.Model):
    """生産タスク - 実際の作業インスタンス"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # 関連性
    template = models.ForeignKey(TaskTemplate, on_delete=models.CASCADE)
    production_plan = models.ForeignKey('production.ProductionPlan', 
                                      on_delete=models.CASCADE)
    work_order = models.CharField(max_length=50)
    
    # 基本情報
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    instructions = models.TextField(blank=True)
    
    # スケジュール
    planned_start = models.DateTimeField()
    planned_end = models.DateTimeField()
    actual_start = models.DateTimeField(null=True, blank=True)
    actual_end = models.DateTimeField(null=True, blank=True)
    
    # 状態管理
    status = models.CharField(max_length=20, choices=[
        ('PENDING', '待機中'),
        ('READY', '準備完了'),
        ('IN_PROGRESS', '実行中'),
        ('PAUSED', '一時停止'),
        ('COMPLETED', '完了'),
        ('CANCELLED', 'キャンセル'),
        ('FAILED', '失敗')
    ], default='PENDING')
    
    # 優先度・期限
    priority = models.IntegerField(choices=[
        (1, '低'),
        (2, '標準'),
        (3, '高'),
        (4, '緊急')
    ], default=2)
    
    # リソース
    assigned_users = models.ManyToManyField('users.CustomUser', 
                                          through='TaskAssignment')
    assigned_machine = models.ForeignKey('machine.Machine', 
                                       on_delete=models.SET_NULL, 
                                       null=True, blank=True)
    
    # 進捗
    progress_percent = models.IntegerField(default=0)
    quantity_planned = models.DecimalField(max_digits=10, decimal_places=2)
    quantity_completed = models.DecimalField(max_digits=10, decimal_places=2, 
                                           default=0)
    
    # 品質
    quality_status = models.CharField(max_length=20, choices=[
        ('PENDING', '未検査'),
        ('PASSED', '合格'),
        ('FAILED', '不合格'),
        ('REWORK', '再作業')
    ], default='PENDING')
    
    # メタデータ
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey('users.CustomUser', 
                                 on_delete=models.SET_NULL, null=True)

class TaskAssignment(models.Model):
    """タスク割り当て"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    task = models.ForeignKey(ProductionTask, on_delete=models.CASCADE)
    user = models.ForeignKey('users.CustomUser', on_delete=models.CASCADE)
    
    role = models.CharField(max_length=20, choices=[
        ('OPERATOR', 'オペレータ'),
        ('SUPERVISOR', '監督者'),
        ('INSPECTOR', '検査員'),
        ('MAINTENANCE', '保守員')
    ])
    
    assigned_at = models.DateTimeField(auto_now_add=True)
    is_primary = models.BooleanField(default=False)

class TaskProgress(models.Model):
    """タスク進捗記録"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    task = models.ForeignKey(ProductionTask, on_delete=models.CASCADE)
    
    # 進捗情報
    timestamp = models.DateTimeField(auto_now_add=True)
    progress_percent = models.IntegerField()
    quantity_completed = models.DecimalField(max_digits=10, decimal_places=2)
    
    # 作業情報
    operator = models.ForeignKey('users.CustomUser', on_delete=models.CASCADE)
    notes = models.TextField(blank=True)
    images = models.JSONField(default=list)  # 画像URL配列
    
    # 問題・遅延
    issues = models.TextField(blank=True)
    delay_reason = models.CharField(max_length=100, blank=True)
    
    # 品質情報
    quality_check = models.BooleanField(default=False)
    quality_notes = models.TextField(blank=True)

class TaskDependency(models.Model):
    """タスク依存関係"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    predecessor = models.ForeignKey(ProductionTask, 
                                  on_delete=models.CASCADE,
                                  related_name='successor_dependencies')
    successor = models.ForeignKey(ProductionTask, 
                                on_delete=models.CASCADE,
                                related_name='predecessor_dependencies')
    
    dependency_type = models.CharField(max_length=20, choices=[
        ('FINISH_TO_START', '完了-開始'),
        ('START_TO_START', '開始-開始'),
        ('FINISH_TO_FINISH', '完了-完了'),
        ('START_TO_FINISH', '開始-完了')
    ], default='FINISH_TO_START')
    
    lag_time = models.DurationField(default=timedelta(0))
    created_at = models.DateTimeField(auto_now_add=True)
```

### 3.3 API設計

#### 🔌 RESTful Endpoints

```python
# urls/task_api.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'templates', views.TaskTemplateViewSet)
router.register(r'tasks', views.ProductionTaskViewSet)
router.register(r'progress', views.TaskProgressViewSet)

urlpatterns = [
    path('api/tasks/', include(router.urls)),
    
    # カスタムエンドポイント
    path('api/tasks/dashboard/', views.TaskDashboardView.as_view()),
    path('api/tasks/schedule/', views.TaskScheduleView.as_view()),
    path('api/tasks/<uuid:task_id>/start/', views.StartTaskView.as_view()),
    path('api/tasks/<uuid:task_id>/complete/', views.CompleteTaskView.as_view()),
    path('api/tasks/<uuid:task_id>/update-progress/', 
         views.UpdateProgressView.as_view()),
    
    # モバイル専用
    path('api/mobile/tasks/', views.MobileTaskListView.as_view()),
    path('api/mobile/tasks/<uuid:task_id>/', views.MobileTaskDetailView.as_view()),
    path('api/mobile/tasks/<uuid:task_id>/scan/', views.QRScanView.as_view()),
]
```

#### 📡 主要API仕様

```json
// POST /api/tasks/
{
  "template_id": "uuid",
  "production_plan_id": "uuid",
  "title": "部品A加工",
  "planned_start": "2024-08-20T08:00:00Z",
  "planned_end": "2024-08-20T12:00:00Z",
  "priority": 3,
  "quantity_planned": 100,
  "assigned_users": ["user_uuid1", "user_uuid2"],
  "assigned_machine": "machine_uuid"
}

// GET /api/tasks/dashboard/
{
  "summary": {
    "total_tasks": 45,
    "in_progress": 12,
    "completed_today": 8,
    "overdue": 3
  },
  "active_tasks": [...],
  "alerts": [...]
}

// PUT /api/tasks/{id}/update-progress/
{
  "progress_percent": 75,
  "quantity_completed": 75,
  "notes": "順調に進捗中",
  "quality_check": true,
  "images": ["url1", "url2"]
}
```

### 3.4 フロントエンド設計

#### 🎨 コンポーネント構造

```typescript
// components/tasks/
├── TaskDashboard.tsx          // メインダッシュボード
├── TaskList.tsx              // タスク一覧
├── TaskCard.tsx              // タスクカード
├── TaskDetail.tsx            // タスク詳細
├── TaskForm.tsx              // タスク作成・編集
├── ProgressTracker.tsx       // 進捗追跡
├── TaskSchedule.tsx          // スケジュール表示
├── QualityChecker.tsx        // 品質チェック
└── mobile/
    ├── MobileTaskList.tsx    // モバイル一覧
    ├── MobileTaskDetail.tsx  // モバイル詳細
    ├── QRScanner.tsx         // QRコードスキャナ
    └── ProgressInput.tsx     // 進捗入力
```

#### 📱 モバイルUI設計

```jsx
// MobileTaskDetail.tsx
const MobileTaskDetail = ({ taskId }) => {
  const [task, setTask] = useState(null);
  const [progress, setProgress] = useState(0);
  
  return (
    <div className="mobile-task-detail">
      {/* ヘッダー */}
      <div className="task-header">
        <h2>{task.title}</h2>
        <Badge variant={task.priority > 3 ? 'danger' : 'primary'}>
          {task.priority_display}
        </Badge>
      </div>
      
      {/* 進捗バー */}
      <ProgressBar 
        now={progress} 
        label={`${progress}%`} 
        className="mb-3" 
      />
      
      {/* アクションボタン */}
      <div className="action-buttons">
        <Button 
          variant="success" 
          onClick={handleStart}
          disabled={task.status !== 'READY'}
        >
          開始
        </Button>
        <Button 
          variant="primary" 
          onClick={handleProgressUpdate}
        >
          進捗更新
        </Button>
        <Button 
          variant="warning" 
          onClick={openQRScanner}
        >
          QRスキャン
        </Button>
      </div>
      
      {/* 詳細情報 */}
      <TaskInstructions instructions={task.instructions} />
      <QualityCheckpoints checkpoints={task.quality_checkpoints} />
    </div>
  );
};
```

## 4. 統合設計

### 4.1 既存システム連携

#### 🔗 Production Module統合
```python
# production/models.py への拡張
class ProductionPlan(models.Model):
    # 既存フィールド...
    
    @property
    def related_tasks(self):
        """関連タスク取得"""
        return ProductionTask.objects.filter(production_plan=self)
    
    def generate_tasks(self):
        """生産計画からタスク自動生成"""
        templates = TaskTemplate.objects.filter(
            process_type='PRODUCTION',
            is_active=True
        )
        
        tasks = []
        for template in templates:
            task = ProductionTask.objects.create(
                template=template,
                production_plan=self,
                title=f"{self.item_name} - {template.name}",
                planned_start=self.start_date,
                planned_end=self.end_date,
                quantity_planned=self.planned_quantity
            )
            tasks.append(task)
        
        return tasks
```

#### 🔗 Quality Module統合
```python
# quality/models.py への拡張
class InspectionResult(models.Model):
    # 既存フィールド...
    related_task = models.ForeignKey('tasks.ProductionTask', 
                                   on_delete=models.SET_NULL, 
                                   null=True, blank=True)
    
    def update_task_quality_status(self):
        """タスクの品質状況更新"""
        if self.related_task:
            if self.judgment == 'PASS':
                self.related_task.quality_status = 'PASSED'
            else:
                self.related_task.quality_status = 'FAILED'
            self.related_task.save()
```

### 4.2 権限・ロール設計

```python
# users/permissions.py
class TaskPermissions:
    """タスク関連権限"""
    
    PERMISSIONS = {
        'operator': [
            'tasks.view_assigned_tasks',
            'tasks.update_task_progress',
            'tasks.start_task',
            'tasks.complete_task'
        ],
        'supervisor': [
            'tasks.view_all_tasks',
            'tasks.create_task',
            'tasks.assign_task',
            'tasks.modify_task_schedule'
        ],
        'manager': [
            'tasks.view_task_analytics',
            'tasks.manage_task_templates',
            'tasks.override_task_status'
        ]
    }
```

## 5. 実装計画

### 5.1 開発フェーズ

#### 📅 Phase 1: コア機能 (4週間)
- [ ] データモデル実装
- [ ] 基本CRUD API
- [ ] ダッシュボード画面
- [ ] タスク一覧・詳細画面

#### 📅 Phase 2: 統合機能 (3週間)
- [ ] 生産計画連携
- [ ] 品質システム連携
- [ ] 進捗トラッキング
- [ ] 通知システム

#### 📅 Phase 3: モバイル対応 (3週間)
- [ ] モバイルUI実装
- [ ] QRコード機能
- [ ] オフライン同期
- [ ] カメラ機能

#### 📅 Phase 4: 高度機能 (2週間)
- [ ] スケジュール最適化
- [ ] 分析・レポート
- [ ] パフォーマンス最適化
- [ ] セキュリティ強化

### 5.2 技術的考慮事項

#### ⚡ パフォーマンス最適化
- **データベース**: インデックス戦略、クエリ最適化
- **キャッシュ**: Redis活用、リアルタイム更新
- **フロントエンド**: 仮想スクロール、遅延読み込み
- **API**: ページネーション、フィルタリング

#### 🔄 リアルタイム更新
```python
# WebSocket implementation
from channels.generic.websocket import AsyncWebsocketConsumer

class TaskProgressConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.room_name = f"task_{self.scope['url_route']['kwargs']['task_id']}"
        await self.channel_layer.group_add(
            self.room_name,
            self.channel_name
        )
        await self.accept()
    
    async def task_progress_update(self, event):
        await self.send(text_data=json.dumps({
            'type': 'progress_update',
            'progress': event['progress'],
            'timestamp': event['timestamp']
        }))
```

## 6. 運用・保守

### 6.1 監視・アラート
- **SLA監視**: タスク完了率、遅延率
- **リソース監視**: CPU、メモリ、DB性能
- **ビジネス監視**: 生産効率、品質指標
- **セキュリティ監視**: 不正アクセス、データ改ざん

### 6.2 バックアップ・復旧
- **データバックアップ**: 日次フル、時間差分
- **災害復旧**: RTO 1時間、RPO 15分
- **テスト復旧**: 月次復旧テスト実施

## 7. 期待効果

### 7.1 定量効果
- **生産効率向上**: 15-20%
- **品質向上**: 不良率10%削減
- **作業時間削減**: 管理業務30%削減
- **可視性向上**: リアルタイム進捗把握

### 7.2 定性効果
- **作業標準化**: 手順統一、品質安定化
- **トレーサビリティ**: 完全な作業履歴管理
- **意思決定支援**: データドリブンな判断
- **現場満足度**: 使いやすいモバイルUI

---

## 📋 実装チェックリスト

### Phase 1: データモデル・基本API
- [ ] TaskTemplate モデル実装
- [ ] ProductionTask モデル実装
- [ ] TaskAssignment モデル実装
- [ ] TaskProgress モデル実装
- [ ] TaskDependency モデル実装
- [ ] 基本CRUD API実装
- [ ] シリアライザー実装
- [ ] 権限設定実装

### Phase 2: フロントエンド基本機能
- [ ] TaskDashboard コンポーネント
- [ ] TaskList コンポーネント
- [ ] TaskDetail コンポーネント
- [ ] TaskForm コンポーネント
- [ ] ProgressTracker コンポーネント
- [ ] 基本ルーティング設定

### Phase 3: 統合機能
- [ ] Production Module連携
- [ ] Quality Module連携
- [ ] 自動タスク生成機能
- [ ] 通知システム実装
- [ ] WebSocket リアルタイム更新

### Phase 4: モバイル対応
- [ ] MobileTaskList コンポーネント
- [ ] MobileTaskDetail コンポーネント
- [ ] QRScanner コンポーネント
- [ ] オフライン同期機能
- [ ] カメラ機能実装

### Phase 5: 高度機能・最適化
- [ ] スケジュール最適化アルゴリズム
- [ ] 分析・レポート機能
- [ ] パフォーマンス最適化
- [ ] セキュリティ強化
- [ ] 負荷テスト・運用準備

## 🚀 次のステップ

1. **要件確認**: ステークホルダーとの要件詳細化
2. **技術検証**: 主要機能のプロトタイプ開発
3. **アーキテクチャ レビュー**: 既存システムとの整合性確認
4. **開発環境準備**: CI/CD パイプライン構築
5. **Phase 1 実装開始**: データモデルから段階的実装

この設計書に基づいて、製造現場の効率性と品質を大幅に向上させる統合タスク管理システムを構築できます。