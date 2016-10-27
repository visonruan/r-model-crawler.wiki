## 启动或停止任务

访问支持的 rest api

| API        | 说明           | 备注  |
| ------------- |:-------------:| -----:|
| /crawl/[version]/tasks/[taskname]      | 支持启动指定[taskname]的任务 | 其中taskname 为定义好的执行爬虫的任务 |
| /crawl/[version]/tasks/[taskname]/subjects/[subject]      | 指定属于任务下某一主题的任务      | 其中 subject为定义服务中爬虫中的某任活动 |
