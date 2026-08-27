# 目錄

- [負載追蹤](#負載追蹤)
  - [從 CloudWatch](#從cloudwatch)
  - [DashBoard](#dashboard)
- [手動清理 90 天以上 index](#手動清理90天以上index)
  - [執行](#執行)
  - [追蹤進度](#追蹤進度)
- [Discover 相關](#discover相關)
  - [Global time format](#global-time-format)
  - [未出現時間選取 + 時間&數量長條圖](#未出現時間選取時間數量長條圖)
- [Index 相關](#index相關)
  - [Fields 未正確列出](#fields未正確列出)
- [Index policy](#index-policy)
  - [列出所有現有的 ISM 策略](#列出所有現有的-ism-策略)
  - [匯出單一策略](#匯出單一策略)
- [Index template](#index-template)
  - [列出所有模板](#列出所有模板)
  - [匯出單一模板](#匯出單一模板)
  - [匯入單一模板](#匯入單一模板)
- [Snapshot 相關](#snapshot相關)
  - [手動清理 snapshot](#手動清理snapshot)
  - [常見做法](#常見做法)
    - [1.1 查所有 Repository 設定](#11-查所有repository設定可看到s3位置)
    - [1.2 查特定 Repository 是否有卡住的執行](#12查特定repository是否有卡住的執行)
    - [1.3 查 Repository 所有 snapshot](#13查repository所有snapshot)
    - [2.1 刪 Repository 設定](#21刪repository設定)
    - [2.2 刪全部 snapshot 含檔案](#22刪全部snapshot含檔案)
    - [2.3 刪部分 snapshot 含檔案](#23刪部分snapshot含檔案)
    - [2.4 刪指定 snapshot 含檔案](#24刪指定snapshot含檔案)
    - [3. 重新註冊 Repository](#3重新註冊-repository)
    - [4. 回復至指定 snapshot](#4回復至指定snapshot)
  - [即刻救援 snapshot](#即刻救援snapshot)
- [Export & Import](#exportimport)
  - [Snapshot Repository](#snapshot-repository)
  - [Component Templates](#component-templates)
  - [Ingest Pipelines](#ingest-pipelines)
  - [Alerting Monitors](#alerting-monitors)
  - [Security（使用者、角色、角色映射、租戶、操作群組）](#security使用者角色角色映射租戶操作群組)
  - [Snapshot Repositories](#snapshot-repositories)
  - [Cluster Settings](#cluster-settings)
  - [Index Transforms](#index-transforms)

# 負載追蹤

#### 從cloudwatch

- JVMMemoryPressure
- ClusterUsedSpace
- CPUUtilization
- ClusterIndexWritesBlocked

https://APREGION.console.aws.amazon.com/cloudwatch/home?region=APREGION#metricsV2?graph=~(metrics~(~(~'AWS*2fES~'JVMMemoryPressure~'DomainName~'ESNAME~'ClientId~'ACCOUNTID)~(~'.~'CPUUtilization~'.~'.~'.~'.~(visible~false)))~view~'timeSeries~stacked~false~region~'APREGION~start~'-PT3H~end~'P0D~stat~'Maximum~period~300)&query=~'*7bAWS*2fES*2cClientId*2cDomainName*7d*20ES

#### DashBoard

https://INSTANCE.es.amazonaws.com/_dashboards

# 手動清理90天以上index

#### 執行
```
curl -u ACCOUNT:PWD -X POST "https://INSTANCE.es.amazonaws.com/INDEX/_delete_by_query?slices=3&wait_for_completion=false" -H "Content-Type: application/json" -d "{\"query\": {\"range\": {\"Timestamp\": {\"lt\": \"now-90d/d\"}}}}"
```
#### 追蹤進度
```
curl -u ACCOUNT:PWD -X GET "https://INSTANCE.es.amazonaws.com/_tasks/THREADID?pretty'
```

# discover相關
#### global time format 
```
-> Dashboards Management
	-> Advanced settings
		-> Date format
			YYYY-MM-DD HH:mm:ss
```
#### 未出現時間選取+時間&數量長條圖
```
-> Dashboards Management
	-> Index patterns
		-> Create index pattern時，需指定Time field，如果未指定需重建
```

# index相關
#### Fields未正確列出
```
點選符號【Refresh field list.】，或重建
```

# index policy
#### 列出所有現有的 ISM 策略
```
GET _plugins/_ism/policies
```
#### 匯出單一策略
```
GET _plugins/_ism/policies/<policy_name>
```

# index template
#### 列出所有模板
```
GET _index_template
```
#### 匯出單一模板
```
GET _index_template/<template_name>
```
#### 匯入單一模板
```
PUT _index_template/<template_name>
{
  ... export JSON content ...
}
```

# snapshot相關

### 手動清理snapshot
```
curl -u ACCOUNT:PWD -X DELETE "https://INSTANCE.es.amazonaws.com/_snapshot/SNAPSHOT/snapshot-2026-08-*?pretty" --max-time 600
```
設max-time 避免逾時

### 常見做法

#### 1.1 查所有Repository設定(可看到s3位置)
```
GET /_snapshot
```
#### 1.2.查特定Repository是否有卡住的執行
```
GET _snapshot/SNAPSHOT/_status
```
#### 1.3.查Repository所有snapshot
```
GET _snapshot/SNAPSHOT/_all
```

#### 2.1.刪Repository設定
```
DELETE _snapshot/SNAPSHOT
```
#### 2.2.刪全部snapshot含檔案
```
DELETE _snapshot/SNAPSHOT/*
```
#### 2.3.刪部分snapshot含檔案
```
DELETE _snapshot/SNAPSHOT/snapshot_2026_08_2*
```
#### 2.4.刪指定snapshot含檔案
```
DELETE _snapshot/SNAPSHOT/snapshot_2026_08_25
```
#### 3.重新註冊 Repository
```
PUT _snapshot/SNAPSHOT
{
"type": "s3",
	"settings": {
	  "bucket": "S3BUCKET",
	  "role_arn": "arn:aws:iam::ACCOUNTID:role/ESROLE",
	  "REGION": "APREGION"
	}
}
```
#### 4.回復至指定snapshot
```
POST _snapshot/SNAPSHOT/snapshot_2026_08_24/_restore
{
  "indices": "*",
  "include_global_state": true
}
```
- "indices": "index1,index2"
		指定要回復的索引，避免整個快照都回復。
- "rename_pattern": "index_(.+)" "rename_replacement": "restored_$1"
		可以在回復時重新命名索引，避免覆蓋現有索引。
- "include_global_state": false
		是否回復集群的全域狀態 (如模板、設定)，通常建議設為 false。

### 即刻救援snapshot

#### 1.當於1.3.遇到異常
```
There was a problem getting the snapshots. 
Could not read repository data because the contents of the repository 
do not match its expected state. 
Open browser console & click below for details.
```
#### 2.用1.2.檢查是否還有執行中運算，有等算完再查一次1.3.
#### 3.用1.1.確認Repository設定S3位置，複製設定json稍後使用，去S3確認是不是檔案亂了(手動刪除才會有此情形)
#### 4.用2.1.刪除，只會刪掉repo設定，snapshot檔案不會刪除

#### 5.用3.重新註冊，請確認執行語法的權限。因為會連動S3，使用opensearch內的帳號下語法，權限會不足，建議用lambda操作
　於lambda->組態->許可->執行腳色，確定腳色有動作iam:PassRole、具有S3操作權限，且信任es.amazonaws.com的腳色
　許可政策
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": [
                "arn:aws:s3:::S3BUCKET",
                "arn:aws:s3:::S3BUCKET"
            ]
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::S3BUCKET/*",
                "arn:aws:s3:::S3BUCKET/*"
            ]
        }
    ]
}
```
　信任的實體
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": [
                    "lambda.amazonaws.com",
                    "es.amazonaws.com"
                ]
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```
#### 6.重新確認repo是否正常產生
#### 7.確認snapshot是否已復原

# Export&Import
#### Snapshot Repository
export
```
GET _snapshot
```
import
```
PUT _snapshot/<repo_name>
{
  ...settings...
}
```
#### Component Templates
export
```
GET /_component_template
```
import
```
PUT /_component_template/<name>
{
  ...settings...
}
```
#### Ingest Pipelines
export
```
GET /_ingest/pipeline
```
import
```
PUT /_ingest/pipeline/{id}
```
#### Alerting Monitors
export
```
GET /_plugins/_alerting/monitors?size=1000
GET /_plugins/_alerting/monitors/{id}
```
import
```
PUT /_plugins/_alerting/monitors/{id}
```
#### Security（使用者、角色、角色映射、租戶、操作群組）
export
```
GET /_plugins/_security/api/roles
GET /_plugins/_security/api/rolesmapping
GET /_plugins/_security/api/internalusers
GET /_plugins/_security/api/actiongroups
（optional）GET /_plugins/_security/api/tenants。
```
import
```
PUT /_plugins/_security/api/.../{name}
```
參考：Security REST API（資源與端點、保留／隱藏資源行為）。

（補充：Security 插件的「使用者與角色」總覽，內部使用者密碼以雜湊存於 .opendistro_security 索引） [docs.opensearch.org], [docs.opens...rch.org.cn] [docs.opensearch.org], [opensearch...arkfly.com]

#### Snapshot Repositories
export
```
GET /_cat/repositories?format=json
GET /_snapshot/{repo}
```
import
```
PUT /_snapshot/{repo}
```
送回 type 與 settings

#### Cluster Settings
export
```
GET /_cluster/settings?include_defaults=true&flat_settings=true
```
import
```
PUT /_cluster/settings
{
  "persistent": {
    "cluster.max_shards_per_node": 500
  },
  "transient": { }  # depends
}
```
persistent ONLY（can use --include-transient act transient at the same time）

#### Index Transforms
export
```
GET /_plugins/_transform/_search
GET /_plugins/_transform/{id}
```
import
```
PUT /_plugins/_transform/{id}
```
