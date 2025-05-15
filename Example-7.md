Add an auto remediation workflow

```
{
  "properties": {
    "owner": "tester",
    "run_strategy": "sequential"
  },
  "workflow": {
    "id": "auto.remediation.pipeline",
    "steps": [
      {
        "subworkflow": {
          "id": "normal_workflow",
          "params": {
            "subworkflow_id": {
              "value": "demo.pipeline",
              "type": "STRING"
            },
            "RUN_TS": {
              "value": "invalid",
              "type": "STRING"
            }
          },
          "failure_mode": "IGNORE_FAILURE",
          "transition": {
            "successors": {
              "check_status": "true"
            }
          }
        }
      },
      {
        "step": {
          "id": "check_status",
          "type": "NoOp",
          "transition": {
            "successors": {
              "recovery": "params.getFromStep('normal_workflow', 'MAESTRO_STEP_STATUS') == 'COMPLETED_WITH_ERROR'",
              "end": "params.getFromStep('normal_workflow', 'MAESTRO_STEP_STATUS') != 'COMPLETED_WITH_ERROR'"
            }
          }
        }
      },
      {
        "subworkflow": {
          "id": "recovery",
          "params": {
            "subworkflow_id": {
              "value": "demo.pipeline",
              "type": "STRING"
            }
          },
          "transition": {
            "successors": {
              "re_run": "true"
            }
          }
        }
      },
      {
        "subworkflow": {
          "id": "re_run",
          "params": {
            "subworkflow_id": {
              "value": "demo.pipeline",
              "type": "STRING"
            }
          },
          "transition": {
            "successors": {
              "end": "true"
            }
          }
        }
      },
      {
        "step": {
          "id": "end",
          "type": "NoOp"
        }
      }
    ]
  }
}
```