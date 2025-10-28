```
{
  "properties": {
    "owner": "tester",
    "run_strategy": "sequential"
  },
  "workflow": {
    "id": "sample-agentic-wf-3",
    "name": "Parallelization workflow",
    "description": "Agentic workflow of parallelization",
    "params": {
      "topic": {
        "value": "Maestro",
        "type": "STRING"
      },
      "apiKey":  {
        "value": "API_KEY",
        "type":  "STRING"
      }
    },
    "steps": [
      {"step": {"id": "start", "type": "NoOp", "transition": {"successors": {"llm1": "true", "llm2": "true", "llm3": "true"}}}},
      {"step": {"id": "llm1", "type": "notebook", "transition": {"successors": {"agg": "true"}},
        "params": {
          "prompt": {
            "value": "Write a story about ${topic}",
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
      }},
      {"step": {"id": "llm2", "type": "notebook", "transition": {"successors": {"agg":  "true"}},
        "params": {
          "prompt": {
            "value": "Write a joke about ${topic}",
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
      }},
      {"step": {"id": "llm3", "type": "notebook", "transition": {"successors": {"agg":  "true"}},
        "params": {
          "prompt": {
            "value": "Write a poem about ${topic}",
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
      }},
      {"step": {"id": "agg", "type": "NoOp", "transition": {},
        "params": {
          "result": {
            "value": ["${llm1__output}", "${llm2__output}", "${llm3__output}"],
            "type": "STRING_ARRAY"
          }}}}
    ]
  }
}
```