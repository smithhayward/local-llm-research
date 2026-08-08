# Test-runner architecture & execution design

Type: grilling
Status: open
Blocked by: 01

## Question

Given LM Studio's actual API/CLI capabilities ([LM Studio API/CLI capabilities](./01-lm-studio-api-capabilities.md)), how should the test-runner be structured — language/tooling choice, the loop across models × suite tasks, model load/unload sequencing, error handling/retries, resumability after a crash mid-batch, and how it hands results off to the run-artifact storage layer?
