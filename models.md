# mymodel — فهرست مدل‌ها و ابزارهای آفلاین

## درباره این فایل

این فهرست بر اساس دو خروجی `tree /f` تهیه شده است که کاربر در پیام خود فرستاده است. مسیرهای `C:` و `I:` مربوط به کامپیوتر کاربر هستند و در این repository وجود ندارند. نام فایل‌ها و پوشه‌ها از همان فهرست‌ها گرفته شده است؛ حجم، سالم‌بودن، نسخه دقیق و قابلیت اجرا بودن آن‌ها در اینجا بررسی نشده است.

- فایل‌های اصلی مدل و فایل‌های تنظیمات مهم همراه آن‌ها آمده است.
- پوشه‌های `.cache`، `.git`، فایل‌های `.metadata`، لاگ‌ها، تصاویر و اسناد `assets` در این فهرست خلاصه شده‌اند.
- فایل‌های `put_*_here` فقط راهنمای قرار دادن مدل هستند و خود مدل نیستند.
- برای استفاده آفلاین، علاوه بر فایل مدل، workflow، custom nodeها و وابستگی‌های نرم‌افزاری نیز باید بررسی و تست شوند.

## مشخصات سیستم ارسال‌شده در مکالمه

| قسمت | مقدار اعلام‌شده |
|---|---|
| کارت گرافیک | NVIDIA GeForce RTX 3060 |
| حافظه گرافیک | 12 GB |
| حافظه رم | 32.0 GB، سرعت 5200 MT/s |
| پردازنده | 13th Gen Intel Core i5-13400، 2.50 GHz |

> حجم کمتر از 44GB به‌تنهایی تضمین اجرای یک مدل نیست؛ مصرف VRAM، رم، workflow و تنظیمات اهمیت دارند.

## ۱) درایو C: — فایل‌های فهرست‌شده

### ریشه

- `mt_model2.txt`

### `checkpoints`

- `sdpose_wholebody_fp16.safetensors`

### `configs`

- `anything_v3.yaml`
- `v1-inference.yaml`
- `v1-inference_clip_skip_2.yaml`
- `v1-inference_clip_skip_2_fp16.yaml`
- `v1-inference_fp16.yaml`
- `v1-inpainting-inference.yaml`
- `v2-inference-v.yaml`
- `v2-inference-v_fp32.yaml`
- `v2-inference.yaml`
- `v2-inference_fp32.yaml`
- `v2-inpainting-inference.yaml`

### `diffusion_models`

- `minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- `minimax_h3_ref2va_pruned_int8_convrot.safetensors`
- `relayvsr_x2_lightx2v_int8_convrot.safetensors`
- `rt_detr_v4-x-hgnet_fp16.safetensors`

### `frame_interpolation`

- `rife_v4.25.safetensors`

### `latent_upscale_models`

- `ltx-2.3-spatial-upscaler-x2-1.1.safetensors`

### `LLM/Huihui_Qwen3_VL_8B`

- `Huihui-Qwen3-VL-8B-Instruct-abliterated.mmproj-f16.gguf`
- `Huihui-Qwen3-VL-8B-Instruct-abliterated.Q8_0.gguf`

### `loras`

- `anima-turbo-lora-v0.1.safetensors`
- `anime2halfreal_flux_klein_9b_r128.safetensors`
- `anime2real-semi.safetensors`
- `anime2real_v2.safetensors`
- `f2k_anything2real_a_patched.safetensors`
- `HENTAI HOTTIE 2.safetensors`
- `klein_snofs_v1_4.safetensors`
- `ltx-2.3-22b-distilled-lora-dynamic_fro09_avg_rank_105_bf16.safetensors`
- `ltx23_anime2real_rank64_v1_4500.safetensors`
- `minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16.safetensors`
- `minimax_h3_ref2v_turbo_8step_v1.1_768p_comfyui_bf16.safetensors`
- `pika_h3_flex_fl2va_v1_bf16.safetensors`
- `pika_h3_flex_ref2va_v1_bf16.safetensors`
- `pika_h3_flex_turbo_4step_fl2va_lite_r32.safetensors`
- `pika_h3_flex_turbo_4step_ref2va_lite_r32.safetensors`

### `model_patches`

- `minimax_h3_fun_controlnet_union_pruned_int8_convrot.safetensors`

### `text_encoders`

- `gemma_3_12B_it_fp4_mixed.safetensors`
- `ltx-2.3_text_projection_bf16.safetensors`
- `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
- `qwen_3_06b_base.safetensors`
- `qwen_3_8b_fp8mixed.safetensors`

### `unet`

- `flux-2-klein-base-9b-fp8.safetensors`
- `ltx-2.3-22b-dev-Q4_K_M.gguf`

### `vae`

- `full_encoder_small_decoder.safetensors`
- `LTX23_audio_vae_bf16.safetensors`
- `LTX23_video_vae_bf16.safetensors`
- `minimax_h3_audio_vae_fp32.safetensors`
- `minimax_h3_video_vae_int8_convrot.safetensors`
- `qwen_image_vae.safetensors`
- `relayvsr_flash_vae_x2_fp32.safetensors`
- `taeltx2_3.safetensors`

### `vae_approx`

- `taef1_decoder.safetensors`
- `taef1_encoder.safetensors`
- `taeltx2_3.safetensors`
- `taesdxl_decoder.safetensors`
- `taesdxl_encoder.safetensors`
- `taesd_decoder.safetensors`
- `taesd_encoder.safetensors`

### پوشه‌های دیگر در فهرست C:

این پوشه‌ها در خروجی فقط فایل راهنمای `put_*_here` داشته‌اند و مدل خاصی در آن‌ها فهرست نشده است:

- `audio_encoders`
- `background_removal`
- `clip`
- `clip_vision`
- `controlnet`
- `detection`
- `diffusers`
- `embeddings`
- `geometry_estimation`
- `gligen`
- `hypernetworks`
- `optical_flow`
- `photomaker`
- `style_models`
- `upscale_models`

`LLM/prompts` نیز در خروجی `tree` خالی فهرست شده است.

## ۲) درایو I: — مدل‌ها و ابزارهای فهرست‌شده

### ریشه

- `Anima_Uncensor_Merge_v1.safetensors`
- `mt_model1.txt`

### `1-Universal_Foundation_LLMs`

#### `Speed/Qwen3.5-9B-Q5_K_M`

- `mmproj-BF16.gguf`
- `Qwen3.5-9B-Q5_K_M.gguf`

### `2-Coding_Agents`

#### `1-Architect_and_Executor/Qwen3-Coder-30B-A3B-Instruct-Q5_K_M`

- `Qwen3-Coder-30B-A3B-Instruct-Q5_K_M.gguf`

#### `3-Inline_Autocomplete/qwen2.5-coder-7b-instruct-q5_k_m`

- `qwen2.5-coder-7b-instruct-q5_k_m.gguf`

### `3-agent`

#### `GLM-4.7-Flash-UD-Q4_K_XL`

- `GLM-4.7-Flash-UD-Q4_K_XL.gguf`

#### `Quality/gpt-oss-20b-GGUF`

- `gpt-oss-20b-MXFP4.gguf`
- `Modelfile`

### `4-Document_Analysis_and_RAG`

#### `gemma-4-12b-it-UD-Q4_K_XL`

- `gemma-4-12b-it-UD-Q4_K_XL.gguf`
- `mmproj-F16.gguf`

### `5-TTS`

#### `MULTI_SPEAKER/Dia2_2B_Dialogue`

فایل‌های اصلی و تنظیمات:

- `model.safetensors`
- `config.json`
- `added_tokens.json`
- `special_tokens_map.json`
- `tokenizer.json`
- `tokenizer_config.json`
- `vocab.json`
- `merges.txt`

#### `TTS_PERSIAN/Chatterbox_TTS_Persian`

- `t3_fa.safetensors`

#### `TTS_PERSIAN/F5_TTS_Persian`

- `model_last.pt`
- `setting.json`
- `vocab.txt`

#### `TTS_PERSIAN/VOICE_DESIGN/Qwen3_TTS_12Hz_VoiceDesign`

- `model.safetensors`
- `config.json`
- `generation_config.json`
- `preprocessor_config.json`
- `tokenizer_config.json`
- `vocab.json`
- `merges.txt`

##### `speech_tokenizer`

- `model.safetensors`
- `config.json`
- `configuration.json`
- `preprocessor_config.json`

#### `ZERO_SHOT_CLONING/F5_TTS_v1_Base/F5TTS_v1_Base`

- `model_1250000.safetensors`
- `vocab.txt`

### `6-STT`

#### `Quality/Whisper_Persian_V4_FP16`

- `Whisper_Persian_V4_FP16.part1.rar`

#### `Speed/Persian_ASR_Whisper_Turbo_Global_Speed`

فایل‌های اصلی و تنظیمات:

- `model.safetensors`
- `config.json`
- `added_tokens.json`
- `generation_config.json`
- `normalizer.json`
- `preprocessor_config.json`
- `special_tokens_map.json`
- `tokenizer.json`
- `tokenizer_config.json`
- `vocab.json`
- `merges.txt`

#### `Speed/Whisper_Large_FA_V1`

مسیر مدل در فهرست:

`whisper-fa/models--vhdm--whisper-large-fa-v1/snapshots/95485391406953c01ffc06724af5a08cb517a325`

فایل‌های اصلی:

- `model.safetensors`
- `config.json`
- `generation_config.json`
- `added_tokens.json`
- `normalizer.json`
- `preprocessor_config.json`
- `special_tokens_map.json`
- `tokenizer_config.json`
- `vocab.json`
- `merges.txt`
- `README.md`
- `training_args.bin`
- `.gitattributes`

### `7-Multimodal`

#### `Quality/Qwen3_Omni_30B_A3B_Quality`

- `mmproj-Qwen3-Omni-30B-A3B-Instruct-Q8_0.gguf`
- `Qwen3-Omni-30B-A3B-Instruct-Q4_K_M.gguf`

#### `Speed/Gemma4_E4B_Speed_Speculative`

- `gemma-4-E4B-it-UD-Q4_K_XL.gguf`
- `mmproj-F16.gguf`

### `8-Uncensored_Models`

#### `Speed/Huihui-gemma-4-12B-abliterated-Q4_K`

- `Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-Q4_K.gguf`
- `mmproj-model-bf16.gguf`

#### `Speed/Huihui_Qwen3_VL_8B`

- `Huihui-Qwen3-VL-8B-Instruct-abliterated.mmproj-f16.gguf`
- `Huihui-Qwen3-VL-8B-Instruct-abliterated.Q8_0.gguf`

### `9-Vision_Models`

#### `Content_Moderation/NSFW_Detector/NSFW`

- `320n.onnx`
- `640m.onnx`
- `model.safetensors`
- `config.json`
- `preprocessor_config.json`

#### `Embeddings/SigLIP2-Giant`

- `model-00001-of-00002.safetensors`
- `model-00002-of-00002.safetensors`
- `model.safetensors.index.json`
- `config.json`
- `preprocessor_config.json`
- `special_tokens_map.json`
- `tokenizer.json`
- `tokenizer.model`
- `tokenizer_config.json`

#### `Embeddings/SigLIP2-So400m-512`

- `model.safetensors`
- `config.json`
- `preprocessor_config.json`
- `special_tokens_map.json`
- `tokenizer.json`
- `tokenizer.model`
- `tokenizer_config.json`

### `AI Tools`

- `Locally.Uncensored_3.1.8_x64-setup.exe`
- `SHA256SUMS.txt`

### `app`

- `anki-26.11-win-x64.msi`
- `AnythingLLMDesktop.exe`
- `Cherry-Studio-2.2.9-win-x64-setup.exe`
- `ComfyUI_windows_portable_nvidia.7z`
- `llama-b13627-bin-win-cuda-12.4-x64.zip`
- `pandoc-3.15-windows-x86_64.msi`

### `embeddings`

- `bge-m3.gguf`
- `Modelfile`

### `ltx2`

#### `gemma/gemma-3-12b-it-bnb-4bit`

فایل‌های مدل و تنظیمات:

- `model-00001-of-00002.safetensors`
- `model-00002-of-00002.safetensors`
- `model.safetensors.index.json`
- `config.json`
- `generation_config.json`
- `chat_template.jinja`
- `chat_template.json`
- `added_tokens.json`
- `special_tokens_map.json`
- `preprocessor_config.json`
- `processor_config.json`
- `tokenizer.json`
- `tokenizer.model`
- `tokenizer_config.json`
- `README.md`
- `.gitattributes`

#### `ltx-2-spatial-upscaler`

- `ltx-2-spatial-upscaler-x2-1.0.safetensors`

#### `ltx2`

- `ltx-2-19b-distilled-fp8.safetensors`

### `Muse Glimmer`

#### `Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_XXS`

- `Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_XXS.gguf`
- `mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf`
- `huggingface_link.txt`

### `ollama_models`

- `.studio_links/acb431fd67/all-minilm-l6-v2.gguf`
- manifestهای فهرست‌شده: `all-minilm/l6-v2` و `bge-m3/latest`
- پوشه `blobs` شامل فایل‌های کش با نام هش‌شده است؛ در این فهرست خلاصه شده است.

### `other/gemma-4-31B-it-UD-Q4_K_XL`

- `gemma-4-31B-it-UD-Q4_K_XL.gguf`
- `mmproj-BF16.gguf`

### `Qwen4`

#### `models/qwen4-35b-a3b/prepared/UD-IQ4_XS`

- `expert-profile-40x256.bin`
- `trunk40-UD-IQ4_XS.gguf`
- `trunk40-UD-IQ4_XS.gguf.prepared.json`

#### `models/qwen4-35b-a3b/prepared/mtp-bf16`

- `mtp-inventory.json`
- `mtp-inventory.md`
- `.mtp_fetch.lock`
- `tensors/mtp.fc_embedding.weight.bin`
- `tensors/mtp.hyper_connection_mixer.hc_norm.weight.bin`
- `tensors/mtp.hyper_connection_mixer.input_mix_weight_down.weight.bin`
- `tensors/mtp.hyper_connection_mixer.input_mix_weight_up.weight.bin`
- `tensors/mtp.layers.0.attn_hyper_connection.block_inject_weight.weight.bin`
- `tensors/mtp.layers.0.attn_hyper_connection.hc_norm.weight.bin`
- `tensors/mtp.layers.0.attn_hyper_connection.input_mix_weight_down.weight.bin`
- `tensors/mtp.layers.0.attn_hyper_connection.input_mix_weight_up.weight.bin`
- `tensors/mtp.layers.0.mlp.experts.down_proj.bin`
- `tensors/mtp.fc_hidden.weight.bin`

#### `models/qwen4-35b-a3b/packs/qwen4-35b-a3b-ud-iq4_xs`

- `.strata-prepared.json`
- `compat-bf16.json`
- `conversions.json`
- `dense.bin`
- `index.txt`
- `native_experts.txt`

#### `models/qwen4-35b-a3b/tokenizer`

- `chat_template.jinja`
- `merges.txt`
- `tokenizer.json`
- `token_type.json`
- `vocab.json`

#### `Qwen4-35B-A3B-UD-IQ4_XS`

- `mmproj-BF16.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

#### `Qwen4-35B-A3B-uncensored-GGUF`

- `Qwen4-35B-A3B-uncensored-Q4_K_M.gguf`
- `mtp-Qwen4-35B-A3B-uncensored-Q8_0.gguf`
- `mmproj-BF16.gguf`
- `huggingface_link.txt`

### `Z-Image-Turbo`

#### ریشه و تنظیمات

- `model_index.json`
- `README.md`
- `.gitattributes`
- `scheduler/scheduler_config.json`

#### `text_encoder`

- `model-00001-of-00003.safetensors`
- `model-00002-of-00003.safetensors`
- `model-00003-of-00003.safetensors`
- `model.safetensors.index.json`
- `config.json`
- `generation_config.json`

#### `tokenizer`

- `merges.txt`
- `tokenizer.json`
- `tokenizer_config.json`
- `vocab.json`

#### `transformer`

- `diffusion_pytorch_model-00001-of-00003.safetensors`
- `diffusion_pytorch_model-00002-of-00003.safetensors`
- `diffusion_pytorch_model-00003-of-00003.safetensors`
- `diffusion_pytorch_model.safetensors.index.json`
- `config.json`

#### `vae`

- `config.json`

> نکته: در بخش `vae` از خروجی `tree` فقط `config.json` فهرست شده بود؛ فایل وزن VAE در همان خروجی دیده نمی‌شود.

## نکات اجرایی ذخیره‌شده از مکالمه

این موارد خلاصه‌ای از گفته‌های قبلی هستند، نه نتیجه آزمایش مستقل در این محیط:

- بخش ویدیو شامل MiniMax H3 و چند نسخه LTX است؛ LTX-2.5 و Wan 2.2 در فهرست فایل‌ها دیده نمی‌شوند.
- Wan 2.2 معمولی ویدیو بی‌صدا تولید می‌کند و صدا معمولاً جداگانه اضافه می‌شود؛ این نکته باید با مستندات همان نسخه بررسی شود.
- برای LTX بهتر است workflow مخصوص همان نسخه و همان ترکیبی از مدل، VAE و text encoder استفاده شود.
- RIFE برای frame interpolation و RelayVSR برای upscaling در فهرست C: وجود دارند.
- قبل از ادعای آفلاین بودن کامل، هر workflow را یک‌بار با اتصال شبکه آزمایش و سپس بدون اینترنت تست کنید.
