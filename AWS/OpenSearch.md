
## 從cloudwatch負載追蹤

- JVMMemoryPressure
- ClusterUsedSpace
- CPUUtilization
- ClusterIndexWritesBlocked

https://APREGION.console.aws.amazon.com/cloudwatch/home?region=APREGION#metricsV2?graph=~(metrics~(~(~'AWS*2fES~'JVMMemoryPressure~'DomainName~'ESNAME~'ClientId~'ACCOUNTID)~(~'.~'CPUUtilization~'.~'.~'.~'.~(visible~false)))~view~'timeSeries~stacked~false~region~'APREGION~start~'-PT3H~end~'P0D~stat~'Maximum~period~300)&query=~'*7bAWS*2fES*2cClientId*2cDomainName*7d*20ES

## DashBoard

https://INSTANCE.es.amazonaws.com/_dashboards

## 手動清理90天以上index

### 執行
curl -u ACCOUNT:PWD -X POST "https://INSTANCE.es.amazonaws.com/INDEX/_delete_by_query?slices=3&wait_for_completion=false" -H "Content-Type: application/json" -d "{\"query\": {\"range\": {\"Timestamp\": {\"lt\": \"now-90d/d\"}}}}"

### 追蹤進度
curl -u ACCOUNT:PWD -X GET "https://INSTANCE.es.amazonaws.com/_tasks/THREADID?pretty'

## 手動清理snapshot

### max-time 避免逾時
curl -u ACCOUNT:PWD -X DELETE "https://INSTANCE.es.amazonaws.com/_snapshot/SNAPSHOT/snapshot-2026-08-*?pretty" --max-time 600
