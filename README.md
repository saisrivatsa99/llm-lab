# LLM Lab

Local LLM experiments on a Windows machine with an RTX 5070 Ti (12GB VRAM). This README is the setup log and measurement record for the project.

## Phase 0: Environment setup

### Hardware and driver
- Verify the GPU and driver: `nvidia-smi`
  - Expected: RTX 5070 Ti, about 12GB memory, CUDA version 12.8 or higher
  - If not, update the driver from nvidia.com before continuing.

### Git
```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
git config --global credential.helper manager
```
- Authentication for pushing to GitHub uses a Personal Access Token (PAT). It's only needed when you add a remote and push.

### Project repo
```powershell
cd C:\projects\repos\AI_LLM
uv init llm-lab
cd llm-lab
git status        # if this is not a repo yet: git init -b main
```
- Confirm `.gitignore` contains `.venv`.
- First commit:
  ```powershell
  git add .
  git commit -m "Phase 0: environment setup (uv, Docker, Ollama on GPU)"
  ```
- Connect to GitHub later:
  ```powershell
  git remote add origin https://github.com/<user>/llm-lab.git
  git push -u origin main
  ```

### uv (Python package manager)
```powershell
winget install --id astral-sh.uv
uv --version
```
- Add dependencies per project with `uv add <package>`.

### Docker Desktop (WSL 2 backend)
1. Enable the Windows feature (admin PowerShell), then restart Windows:
   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
   ```
   - If this fails with "Class not registered," use DISM:
     ```powershell
     dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
     ```
   - Restart Windows after either command.
2. Confirm WSL: `wsl --status`. If missing or not on version 2, run `wsl --install` and reboot.
3. Open Docker Desktop and wait for "Engine running."
4. Verify:
   ```powershell
   docker version
   docker run hello-world
   ```
5. Cleanup:
   ```powershell
   docker ps -a                  # should be empty after cleanup
   docker image rm hello-world   # optional
   ```

WSL resource limits (Settings app, Memory and processor):
- Processor count: 12 (WSL caps this at the host's logical processor count anyway)
- Memory size: 7788 MB. This is the ceiling for everything running inside Docker. Raise it if containers hit memory limits.
- After any change, run `wsl --shutdown` and restart Docker Desktop.

### Ollama
```powershell
irm https://ollama.com/install.ps1 | iex      # PowerShell only, not Command Prompt
ollama run llama3.2:3b --verbose
```
- In a second PowerShell window, run `nvidia-smi`. VRAM use should jump and an `ollama` process should appear.
- Run `ollama ps`. It should show `100% GPU` for the model.
- Chat with the model, then record timings from the `--verbose` output.
- Exit with `/bye`.
- Ollama keeps the model in VRAM for about 5 minutes after you leave. Free it immediately with:
  ```powershell
  ollama stop llama3.2:3b
  ```

## Useful commands

| Task | Command |
|---|---|
| GPU status | `nvidia-smi` |
| Loaded Ollama models | `ollama ps` |
| Stop a model | `ollama stop <model>` |
| Running containers | `docker ps` |
| All containers | `docker ps -a` |
| WSL status | `wsl --status` |
| Restart WSL | `wsl --shutdown` |

## Measurements

| Date | Model | Hardware | Load time | Prompt tokens/s | Eval tokens/s | Total time | Notes |
|---|---|---|---|---|---|---|---|
| 2026-11-26 | llama3.2:3b | RTX 5070 Ti | not measured (cold start pending) | 94.13 | 173.22 | 977.6 ms | Capital of the Moon prompt, 111 tokens generated, model already loaded |
| 2026-11-26 | llama3.2:3b | RTX 5070 Ti | not measured (cold start pending) | 156.27 | 163.81 | 3.75 s | Nginx vs. Caddy prompt, 575 tokens generated, model already loaded |

## Log

- 2026-11-26: Phase 0 complete on Windows. Docker Desktop needed Virtual Machine Platform enabled (DISM worked after the PowerShell cmdlet failed). Docker `hello-world` ran and was cleaned up.
- 2026-11-26: Ran llama3.2:3b with `--verbose` on RTX 5070 Ti (driver 621.01, CUDA 13.5). Eval throughput was about 164 to 173 tokens/s across two prompts. Cold-start load time still needs measuring with `ollama stop` followed by `nvidia-smi` and `ollama ps` during the first response.
