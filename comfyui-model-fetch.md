---
name: comfyui-model-fetch
description: "Use when downloading ComfyUI models or a workflow misses models. Fetch via hf-mirror/ModelScope to the shared dir, or read logs for missing models + substitutes."
---

# ComfyUI Model Fetch & Missing-Model Diagnosis

ComfyUI runs on a Windows machine through Comfy Desktop. Its built-in downloader is hardcoded to huggingface.co and cannot be redirected, and huggingface.co is unreachable on this network (timeout). Fetch models from a domestic mirror and place them in the shared models dir. Never attempt router/DNS hijacking: HTTPS certificates will not match and the download fails.

ComfyUI lives on the Windows machine, NOT on a Linux/gateway host; never search the Linux filesystem for it. No brute-force `find`/`where`.

## Interaction contract (mandatory user checkpoints)

This skill is conversational, never autonomous. Do not run it end-to-end silently. Stop at each checkpoint and wait for the user's reply before continuing:
- **C1 first-use calibration**: after speed tests, report both mirrors' reachability + speeds to the user, then ask which mirror to fix as default. Wait for the answer; record it in memory.
- **C2 diagnose**: ask the user to click Run in ComfyUI and wait for confirmation (or detect the new run in the log). Tell them the missing-model errors ComfyUI pops up are expected — ignore them; the agent reads the backend logs automatically and that is the source of truth, so the user need not report or paste the errors.
- **C3 diagnose**: after reading logs, report missing models + target folders + labeled substitutes, and wait for the user to choose what to download.
- **C4 download**: state what you will download and where, and only proceed after the user's go-ahead (their C3 choice).
- **C5 after download**: report completion (file, mirror, speed, verified size, target folder) plus the next step (refresh the missing-models panel or rescan, then retry Run); if more models are still missing, list them and ask before downloading.
If a checkpoint's reply is missing, stop and ask; never proceed on assumption. Performing two checkpoints' worth of actions without user input in between is a bug.

## Setup: discover the install, then set variables

The install location is machine-specific. Do not hardcode or brute-force it:
1. Search memory for the ComfyUI install path; use it if found.
2. If first use / no memory record, ask the user where ComfyUI is installed.
3. Confirm official Comfy Desktop layout: a base dir with `ComfyUI-Installs`, `ComfyUI-Shared`, `ComfyUI-Cache` siblings; install at `ComfyUI-Installs/<id>/ComfyUI`. Portable / manual / other-manager layouts are out of scope — stop and flag.
4. Optional cross-check: a running ComfyUI python process `ExecutablePath` ends with `.venv/Scripts/python.exe` under the install root (cut that suffix). Do not parse `main.py` from the command line (it is relative); comfy-agent `--comfy-path` is an absolute root.
5. Version: read `<root>/comfyui_version.py` (`__version__`).

Then set these three variables to the discovered absolute paths at the top of any PowerShell session:
```powershell
$ComfyRoot = '<install root, e.g. .../ComfyUI-Installs/<id>/ComfyUI>'
$ModelsRoot = '<base>/ComfyUI-Shared/models'
$Log = '<install root parent>/logs/comfyui.log'   # also check $ComfyRoot/user/comfyui.log
```

## Source selection (every download)

huggingface.co is unreachable on this network (100% packet loss); never target it directly. Do not rank mirrors by a fixed speed list. Pick by two tests, in order:
1. Availability: the source must host the exact file. ModelScope mirrors a subset (Chinese-origin plus some repackaged models); hf-mirror mirrors everything on HuggingFace. A model missing from ModelScope must go through hf-mirror.
2. Speed on the current network: among sources that host the file, prefer the faster and reachable one. Speeds are network- and time-dependent measurements, not constants. Before a >1 GB download run the ping + short speed sample and pick accordingly; re-measure when the network changes.

Defaults to verify, not assume: on mainland-China networks ModelScope is usually faster for models it hosts; hf-mirror is the universal fallback for HuggingFace-only files.

If memory records a user-chosen default mirror, start from it. With no record (first use), run the First-use calibration below before trusting any speed figure.

Domain-swap rule: `https://huggingface.co/<repo>/resolve/main/<category>/<file>` becomes `https://hf-mirror.com/<repo>/resolve/main/<category>/<file>`; the path after the domain is identical.

Range caveat: hf-mirror supports HTTP Range/resume. ModelScope resolve URLs reject Range (403) — download via a full GET or the modelscope SDK/CLI, not a ranged request.

Gated models (FLUX, official LTX) return 403 on hf-mirror; they need a VPN + HF token or a ModelScope re-upload. Do not retry the mirror for them.

## First-use calibration (pick and fix the default mirror)

On first use (no mirror choice recorded in memory), do not assume a default mirror:
1. Connectivity: ping/HEAD ModelScope and hf-mirror.
2. Small-file speed test: `Test-SpeedFile` (Commands) on a small file (≤20 MB) that each mirror hosts; it writes a temp file, measures, and deletes it (no residue).
3. Checkpoint C1: report reachability + measured speeds for both mirrors to the user, and wait.
4. Ask the user which mirror to fix as the default; record the choice in memory only after they answer.
Later uses start from the recorded default; re-calibrate only if the user asks or the network clearly changed.

## Branch A — Download a model

1. Identify target and category: the exact `.safetensors` filename; category = repo-path segment after `resolve/main/` or `resolve/master/` (e.g. `diffusion_models/`, `text_encoders/`, `vae/`); flat repo → infer or ask. Done when you can name the file + target folder under `$ModelsRoot`.
2. Resolve source from a model name: search ModelScope/HuggingFace, check comfy.org hub, or read the workflow template's model references; prefer a repo hosting the exact file.
3. Check free disk on the target drive vs file size; warn and stop if insufficient.
4. Build URL per Source selection: ModelScope `https://modelscope.cn/models/<ns>/<name>/resolve/master/<category>/<file>` (full GET); hf-mirror `https://hf-mirror.com/<repo>/resolve/main/<category>/<file>` (Range OK).
5. Checkpoint C4: state what you will download and where, get the user's go-ahead (or their C3 choice), then download with `Get-ModelFile` (Commands): `.part` temp → verify → move on success; failure leaves no partial.
6. Interrupted download: ModelScope cannot resume (rerun full GET); hf-mirror can resume (Range) or switch to it. Never leave a partial in the models dir.
7. Confirm placement: list the target category folder and confirm the file at expected size.
8. Checkpoint C5: report completion to the user — filename, which mirror, speed, verified size, target folder. Tell them the backend validates the new model immediately but the frontend missing-models panel caches its list: click that panel's refresh (circular arrow) or rescan to clear it, then click Run again to retry. Do NOT click the panel's download / download-all buttons (built-in downloader → huggingface.co → times out). If other models are still missing, list them and ask whether to continue.
9. Optional: verify integrity by hashing against a known-good copy or a workflow-provided SHA-256; for several models, loop `Get-ModelFile`.

## Branch B — Diagnose missing models

Trigger: the user asks what a workflow is missing, or a run failed.

1. Locate the install per Setup (memory first; ask if first-time/unknown).
2. Checkpoint C2: ask the user to click Run (queue) in ComfyUI; tell them the missing-model errors ComfyUI shows are expected — ignore them (the agent reads the backend logs automatically; that is the source of truth). Wait for confirmation they clicked (or detect the new run in the log), then read `$Log` and find the `Failed to validate prompt` / `Value not in list` block.
3. For each error: node type, missing filename, and the `not in [...]` inventory; map node→folder (UNETLoader→`diffusion_models`, VAELoader→`vae`, CLIPLoader→`text_encoders`, LoadImage→`input`, an image the user supplies).
4. Labeled substitutes from the inventory: same base model different quantization = safe swap; a different task variant (e.g. missing `minimax_h3_image_*` while only `fl2va`/`ref2va` exist) = not a substitute, advise downloading the correct file.
5. Checkpoint C3: report missing files + target folders + labeled substitutes and wait for the user to choose; do not download before that choice. On choice, state what/where (C4), then run Branch A.

## Rules

- Never report a model as downloaded unless verified present in the target folder at expected size.
- Never substitute across task variants without flagging it won't produce the intended result.
- Keep the app's own downloader out of the plan; it only reaches huggingface.co and times out.
- Treat LoadImage inputs as user-supplied files, not model downloads.
- Frontend/backend sync caveat: the backend rescans model dirs on every validation (the log is the source of truth and sees newly added models immediately), but the frontend UI (missing-models panel, loader dropdowns) caches its scan and lags — after adding a model the frontend can still show it missing until the user refreshes/rescans or restarts ComfyUI. Judge presence by the backend log, not the frontend; after downloads tell the user to refresh/rescan or restart to sync the frontend.

## Commands (PowerShell)

Read latest log + validation errors:
```powershell
Get-Content $Log -Tail 80
Select-String -Path $Log -Pattern 'Failed to validate prompt|Value not in list' | Select-Object -Last 30 | ForEach-Object { $_.Line }
```

List a models category:
```powershell
Get-ChildItem (Join-Path $ModelsRoot 'text_encoders') | Select-Object Name,@{n='MB';e={[math]::Round($_.Length/1MB,1)}}
```

Source connectivity & speed:
```powershell
foreach ($s in @('modelscope.cn','hf-mirror.com','huggingface.co')) { Write-Output ('== '+$s+' =='); ping -n 4 $s }
```

First-use small-file speed test (write temp, measure, delete):
```powershell
function Test-SpeedFile($name,$url){
  $tmp = Join-Path $env:TEMP ('calib_'+[guid]::NewGuid().ToString('N')+'.bin')
  try {
    $req=[System.Net.HttpWebRequest]::Create($url); $req.Timeout=60000; $req.ReadWriteTimeout=60000
    $req.UserAgent='Mozilla/5.0 (Windows NT 10.0; Win64; x64)'
    $sw=[System.Diagnostics.Stopwatch]::StartNew(); $resp=$req.GetResponse()
    $stream=$resp.GetResponseStream(); $fs=[System.IO.File]::Create($tmp)
    $buf=New-Object byte[] 262144; $total=0
    while(($r=$stream.Read($buf,0,$buf.Length)) -gt 0 -and $total -lt 20MB){ $fs.Write($buf,0,$r); $total+=$r }
    $sw.Stop(); $fs.Close(); $stream.Close(); $resp.Close()
    $sec=[Math]::Max($sw.Elapsed.TotalSeconds,0.001)
    Write-Output ($name+': '+[math]::Round($total/1MB,1)+'MB in '+[math]::Round($sec,1)+'s = '+[math]::Round(($total/1MB)/$sec,2)+' MB/s')
  } finally { Remove-Item $tmp -Force -ErrorAction SilentlyContinue }
}
```

Verified zero-dependency download (atomic: .part → verify → move; remove partial on failure):
```powershell
function Get-ModelFile {
  param([string]$Url,[string]$OutDir,[string]$OutName)
  if(!(Test-Path $OutDir)){ New-Item -ItemType Directory -Path $OutDir -Force | Out-Null }
  $Final = Join-Path $OutDir $OutName
  $Tmp = "$Final.part"
  try {
    $req=[System.Net.HttpWebRequest]::Create($Url); $req.Timeout=180000; $req.ReadWriteTimeout=180000
    $req.UserAgent='Mozilla/5.0 (Windows NT 10.0; Win64; x64)'
    $resp=$req.GetResponse(); $serverLen=[int64]$resp.ContentLength
    $stream=$resp.GetResponseStream(); $fs=[System.IO.File]::Create($Tmp)
    $buf=New-Object byte[] 1048576; $sw=[System.Diagnostics.Stopwatch]::StartNew(); $written=[int64]0
    while(($r=$stream.Read($buf,0,$buf.Length)) -gt 0){ $fs.Write($buf,0,$r); $written+=$r }
    $fs.Close(); $stream.Close(); $resp.Close(); $sw.Stop()
    $sec=[math]::Max($sw.Elapsed.TotalSeconds,0.001)
    $tmpLen=(Get-Item $Tmp).Length
    if($written -ne $serverLen -or $tmpLen -ne $written){ throw ("size mismatch written=$written server=$serverLen disk=$tmpLen") }
    Move-Item -Path $Tmp -Destination $Final -Force
    Write-Output ('OK  '+[math]::Round($written/1MB,1)+'MB  '+[math]::Round(($written/1MB)/$sec,2)+'MB/s  -> '+$Final)
  } catch {
    Remove-Item $Tmp -Force -ErrorAction SilentlyContinue
    Write-Output ('FAILED, partial removed: '+$_.Exception.Message)
    throw
  }
}
Get-ModelFile -Url 'https://modelscope.cn/models/<ns>/<name>/resolve/master/<cat>/<file>' -OutDir (Join-Path $ModelsRoot '<cat>') -OutName '<file>'
```

Check free disk before a large download:
```powershell
$drive = (Get-Item $ModelsRoot).PSDrive.Name   # drive of the models dir, no hardcoded letter
Get-PSDrive $drive | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
```

HEAD-check a mirror URL (status + size):
```powershell
try { $r=Invoke-WebRequest 'https://hf-mirror.com/<repo>/resolve/main/<cat>/<file>' -Method Head -TimeoutSec 15 -UseBasicParsing; $r.StatusCode; $r.Headers['Content-Length'] } catch { $_.Exception.Message }
```
