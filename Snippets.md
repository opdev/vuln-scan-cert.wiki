Cleanup all pipelineRuns:

```
$ tkn pipelinerun list | awk '{print $1}' | tail -n +1 | xargs tkn pipelinerun delete
```