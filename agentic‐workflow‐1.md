```
{
  "properties": {
    "owner": "tester",
    "run_strategy": "sequential"
  },
  "workflow": {
    "id": "sample-agentic-wf-1",
    "name": "Prompt chaining workflow",
    "description": "Agentic workflow of prompt chaining using conditional branch feature",
    "params": {
      "prompt":  {
        "value": "Write a short poem about Maestro",
        "type":  "STRING"
      },
      "apiKey":  {
        "value": "API_KEY",
        "type":  "STRING"
      }
    },
    "steps": [
      {"step": {"id": "llm1", "type": "notebook", "transition": {"successors": {"llm2": "output.contains('Maestro')", "exit": "!output.contains('Maestro')"}},
        "params": {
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
      {"step": {"id": "llm2", "type": "notebook", "transition": {"successors": {"llm3":  "true"}},
        "params": {
          "prompt": {
            "expression": "'Make this poem longer: ' + params.getFromStep('llm1', 'output')",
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
      {"step": {"id": "llm3", "type": "notebook", "transition": {"successors": {"exit":  "true"}},
        "params": {
          "prompt": {
            "expression": "'Add a surprising twist to this poem: ' + params.getFromStep('llm2', 'output')",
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
      {"step": {"id": "exit", "type": "NoOp", "transition": {}}}
    ]
  }
}
```