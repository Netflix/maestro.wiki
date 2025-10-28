```
{
  "properties": {
    "owner": "tester",
    "run_strategy": "sequential"
  },
  "workflow": {
    "id": "sample-agentic-wf-4",
    "name": "Orchestrator-workers workflow",
    "description": "Agentic workflow of orchestrator-workers using foreach feature",
    "params": {
      "prompt":  {
        "value": "Write a technical report for Netflix Maestro",
        "type":  "STRING"
      },
      "apiKey":  {
        "value": "API_KEY",
        "type":  "STRING"
      }
    },
    "steps": [
      {"step": {"id": "planner", "type": "notebook", "transition": {"successors": {"split": "true"}},
        "params": {
          "system_prompt":  {
            "value": "Generate a plan for the given user request. break down the plan into a few distinct tasks. concatenate those tasks into a string separated by '&&&', e.g. task1&&&task2&&&task3.",
            "type":  "STRING"
          },
          "kubernetes": {
            "value": {
              "image": {
                "value": "maestro-worker:local",
                "type": "STRING"
              },
              "env": {
                "value": {
                  "API_KEY": "${apiKey}"
                },
                "type": "STRING_MAP"
              }
            },
            "type": "MAP"
          },
          "notebook": {
            "value": {
              "input_path": {
                "value": "https://raw.githubusercontent.com/oss-maestro/maestro-notebook-templates/refs/heads/main/examples/llm_call.ipynb",
                "type": "STRING"
              }
            },
            "type": "MAP"
          },
          "output": {
            "value": "default",
            "type": "STRING"
          }
        }
      }},
      {"foreach": {
        "id": "split",
        "params": {"loop_params": {
          "value": {
            "taskPrompt": {
              "expression": "return planner__output.split('&&&');",
              "type": "STRING_ARRAY"}
          },
          "type": "MAP"
        }},
        "transition": {"successors": {"end": "true"}},
        "steps": [
          {
            "step": {
              "id": "llmWorker",
              "type": "notebook",
              "params": {
                "prompt": {
                  "value": "${taskPrompt}",
                  "type": "STRING"
                },
                "kubernetes": {
                  "value": {
                    "image": {
                      "value": "maestro-worker:local",
                      "type": "STRING"
                    },
                    "env": {
                      "value": {
                        "API_KEY": "${apiKey}"
                      },
                      "type": "STRING_MAP"
                    }
                  },
                  "type": "MAP"
                },
                "notebook": {
                  "value": {
                    "input_path": {
                      "value": "https://raw.githubusercontent.com/oss-maestro/maestro-notebook-templates/refs/heads/main/examples/llm_call.ipynb",
                      "type": "STRING"
                    }
                  },
                  "type": "MAP"
                },
                "output": {
                  "value": "default",
                  "type": "STRING"
                }
              }
            }
          }
        ]
      }},
      {"step": {"id": "end", "type": "NoOp", "transition": {},
        "params": {
          "result": {
            "expression": "return params.getFromForeach('split', 'llmWorker', 'output')",
            "type": "STRING_ARRAY"
          }}}}
    ]
  }
}
```