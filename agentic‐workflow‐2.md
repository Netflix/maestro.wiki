```
{
  "properties": {
    "owner": "tester",
    "run_strategy": "sequential"
  },
  "workflow": {
    "id": "sample-agentic-wf-2",
    "name": "Routing workflow",
    "description": "Agentic workflow of routing using conditional branch feature",
    "params": {
      "prompt":  {
        "value": "Write a poem about Maestro",
        "type":  "STRING"
      },
      "apiKey":  {
        "value": "API_KEY",
        "type":  "STRING"
      }
    },
    "steps": [
      {"step": {"id": "router", "type": "notebook", "transition": {"successors": {"llm1": "output=='story'","llm2": "output=='joke'", "llm3": "output=='poem'"}},
        "params": {
          "system_prompt":  {
            "value": "Route the input to story, joke, or poem based on the user's prompt. You should only output a single word from 'story', 'joke', or 'poem'.",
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
      {"step": {"id": "llm1", "type": "notebook", "transition": {"successors": {"end": "true"}},
        "params": {
          "prompt": {
            "value": "Write a story about Maestro",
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
      {"step": {"id": "llm2", "type": "notebook", "transition": {"successors": {"end":  "true"}},
        "params": {
          "prompt": {
            "value": "Write a joke about Maestro",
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
      {"step": {"id": "llm3", "type": "notebook", "transition": {"successors": {"end":  "true"}},
        "params": {
          "prompt": {
            "value": "Write a poem about Maestro",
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
      {"step": {"id": "end", "type": "NoOp", "transition": {},
        "params": {
          "result": {
            "expression": "if (router__output=='story') return params.getFromStep('llm1', 'output'); else if (router__output=='joke') return params.getFromStep('llm2', 'output'); else if (router__output=='poem') return params.getFromStep('llm3', 'output'); else return 'invalid';",
            "type": "STRING"
          }}}}
    ]
  }
}
```