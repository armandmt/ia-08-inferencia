# Model deployment

The model runs with Docker on the machine described in `MACHINE.md`. If it is remote, run the commands through the ssh command written there.

## Docker

- Before writing or changing the compose file, read the current documentation of the engine on the web. Do not rely on memory: engines change every week.
- One compose file, `compose.yml`, in the root of the repository.
- Use the official image of the engine, with the version pinned. Never `latest`.
- Publish the port only on 127.0.0.1: `"127.0.0.1:<port>:<port>"`.
- Model weights go in a named Docker volume, so they are downloaded only once. Never in the repository.
- The model must fit in the memory that Docker gives to containers (`docker info`). With Docker Desktop it can be less than the RAM of the machine.
- `tokens.env` is only for a token that a model download needs, passed with `env_file`. Never write tokens in the compose file. The server has no API key if the engine allows it: it only listens on 127.0.0.1. If the engine requires one, let the engine generate it and keep it inside its volume: never write it in the repository or in `MACHINE.md`, and never show it in the chat.
- Give the container the GPU only if the proposal in `MACHINE.md` uses it. NVIDIA: `gpus: all`. AMD: pass `/dev/dri` with `devices` and add the ids of the host groups `video` and `render` with `group_add`.
- `restart: "no"`: the model must not come back after a reboot.
- Show the compose file and wait for the user to say yes before starting it.
- Ask before stopping a container, downloading an image or a model, or deleting a volume.
- Never stop, reuse or remove a container that this project did not start.
- Explanations to the user in Catalan. File contents in English.
