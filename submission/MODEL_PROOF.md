# Model proof# Model proof

- Model and size: Qwen2.5-Coder 1.5B, 986 MB on disk (1.5B parameters).
- Quantization: Q4_K_M (ollama show qwen2.5-coder:1.5b).
- Runtime: Ollama 0.40.26.
- Exact run command:

    OLLAMA_NUM_GPU=0 CUDA_VISIBLE_DEVICES='' ollama run qwen2.5-coder:1.5b "Review these proposed bug fixes for likely edge cases: preserve 404 rather than wrapping HTTPException in a broad catch; select config records with kind=config and deleted_at=None; keep missing deleted_at treated as live; serialize updated_at as ISO text; use splitlines for CRLF env files; count every message; batch usage reads into one project query and one message query filtered by both user_id and owned project IDs; protect session counter read-modify-write with a lock; forward authorization and request id to downstream service. Return only overlooked edge cases and caution if uncertain. Do not invent repository facts."
- `python scripts/cpu_check.py` output:
  ```text
  platform: Linux-6.8.0-1073-azure-x86_64-with-glibc2.39
  cpu cores: 4
  RAM GB: 15.6
  NVIDIA GPU visible: none
  ```

