# Changelog

All notable changes to the Game-Changing Translator project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.5.5] - 2026-12-19

### Added
- **Gemini Helium Translation Support**: Added Google's `Gemini Helium` (`gemini-helium`) model as a premium subtitle translation engine (translation only; disabled for OCR):
  - Configured with `thinking_level="minimal"` (near-off thinking) and `max_output_tokens=2048` headroom for fast, idiomatic real-time subtitle translation while omitting deprecated sampling parameters (`temperature`, `top_p`, `top_k`).

### Changed
- **Deprecated Gemini 3.7 Flash Removal**: Removed the Google-deprecated `Gemini 3.7 Flash` (`gemini-3.7-flash`) model from the Gemini model catalog, provider logic, and documentation. Saved configurations still pointing to `Gemini 3.7 Flash` are automatically migrated to `Gemini 3.8 Flash` (`gemini-3.8-flash`) on startup.

### Fixed
- **Voice-Over (TTS) UI Freeze / Deadlock Elimination**: Resolved two concurrency deadlocks that could cause the application to stop responding (`AppHangB1`) when stopping translation, switching voice-over modes, or closing the app during active speech synthesis:
  - Eliminated lock-order inversion between `SpeechFilter` and `TTSHandler` by delivering speech-filter callbacks asynchronously via a lock-free single-drainer outbox and enforcing a strict acyclic lock hierarchy with no Qt signal emissions, thread-pool submissions, or audio playback calls under `TTSHandler._lock`.
  - Eliminated PortAudio callback self-deadlocks in `TTSAudioPlayer` by separating stream lifecycle operations (`_stream_lock`) from audio buffer state (`_lock`) and moving PortAudio `stop()`/`close()`/`start()` calls and completion callback dispatch outside the audio callback lock.
  - Added generation and epoch fencing across `SpeechFilter`, `TTSHandler`, and `TTSAudioPlayer` so stale synthesis workers, queued utterances, demo announcements, or fallback playback attempts cannot race `stop()`, mode switches, or `shutdown()`.
  - Fixed session and demo-announcement wedging when switching live between active voice-over modes during synthesis (via explicit session claim ownership and a dedicated `_demo_epoch`), and attached deferred completion callbacks when multi-sentence playback chains abort mid-stream so queued pre-synthesized utterances preserve FIFO playback order.
  - Fixed multi-sentence playback chains wedging session state if a trailing sentence produces empty audio or its append is rejected, and guarded `SupertonicEngine` voice style cache access with a thread lock.
- **Gemini Thinking-Token Cost Tracking**: Included `thoughts_token_count` in Gemini output token accounting so API Usage statistics and logs accurately reflect Google billing.
- **File Cache Toggle Crash (`UnboundLocalError`)**: Initialized `file_cache_hit = None` before checking provider file caches in `TranslationHandler.translate_text()`, preventing `cannot access local variable 'file_cache_hit' where it is not associated with a value` errors whenever file caching is disabled for Gemini, DeepInfra, or DeepL.
- **Voice-Over (TTS) ALL-CAPS Pronunciation**: Added selective ALL-CAPS normalization in `TTSTextPreprocessor` (applied strictly before Supertonic 3 synthesis, without altering displayed overlay subtitles or caches) so uppercase words and game UI labels (e.g. `POCZTA`, `NOWA GRA`) are pronounced naturally with intact digraphs instead of being spelled out letter-by-letter, while preserving genuine spelled-out acronyms (`HP`, `MP`, `NPC`, `RPG`, `DLC`, `OK`, `USA`, `CPU`, `GPU`, etc.), Roman numerals (`II`–`XX`), and digit-attached codes (`3D`, `4K`, `PS5`).

## [4.5.3] - 2026-10-08

### Changed
- **Gemini API Parameter Compliance (Google deprecation)**: Removed all deprecated generation parameters from Gemini requests to prevent future `400 INVALID_ARGUMENT` errors:
  - Removed `temperature`, `top_p`, and `top_k` from every Gemini translation and OCR configuration, including the default Gemini 3.0–3.1 path.
  - Removed legacy `thinking_budget`; Gemini 3.x requests now use `thinking_level` only (`minimal` for 3.1/3.5/3.6, `low` for 3.7/3.8).
  - The generic default configuration now sends no sampling or thinking parameters and relies on model defaults.

### Fixed
- **Gemini SDK declaration**: `requirements.txt` and `setup.py` now declare the SDK actually used by the code (`google-genai>=2.0.0`) instead of the unused legacy `google-generativeai`. Fresh installs via `install_dependencies.bat` now install the correct Gemini SDK.

## [4.5.2] - 2026-09-08

### Added
- **Gemini 3.7 Flash & Gemini 3.8 Flash Translation Support**: Added full support for Google's frontier models (`gemini-3.7-flash` and `gemini-3.8-flash`) as translation engines:
  - Configured with `thinking_level="low"` to ensure rapid real-time subtitle translation and low latency while preventing `400 INVALID_ARGUMENT` errors (resolving the deprecation of the `MINIMAL` thinking level).
  - Automatically omitted deprecated sampling parameters (`temperature`, `top_p`, `top_k`) for Gemini 3.7+ models.

### Changed
- **Context-Aware Demo Announcement Language**: In the Free trial tier, demo start and expiration announcements now dynamically match the active mode's language — spoken in the native source language when using **Read Original Subtitles (No Translation)**, and in the target language when using translation modes (**Voice-Over Only** or **Voice-Over and Subtitles**).

## [4.5.1] - 2026-08-22

### Added
- **Full / Lite update packages**: If Supertonic TTS neural models are already installed locally, the app automatically downloads the smaller Lite installer (~50 MB instead of ~410 MB) and safely preserves the existing models with validation and rollback.
- **Disaster-Recovery Backups (`%APPDATA%`)**: Automatic timestamped snapshots of user data (`ocr_translator_config.ini`, `licence_data.json`, all `.ctp`/`.cop` prompt profiles) stored in `%APPDATA%\GameChangingTranslator\backups\`. Snapshots are created strictly on application exit and before every update. Chronological FIFO rotation keeps the 5 newest snapshots (with golden licence protection and content deduplication).
- **MASTER Anchor Vault (`MASTER/`)**: Permanent storage for your PRO licence and API keys only; during restore, missing licence or API keys are automatically fused into the restored settings from MASTER.
- **Restore Settings/Licence from Backup (About tab)**: One-click restore of settings, PRO licence, and prompt profiles from the `%APPDATA%` backup store. The app automatically restarts after restoring so the restored state (including PRO status) is fully applied without risking settings overwrite.
- **PRO Licence Grace Period (offline)**: If online licence verification fails due to a connection problem (no internet or a firewall blocking the newly updated exe), PRO remains active for up to 7 days since the last successful online verification (tracked via `last_online_verified_at` in `licence_data.json`).
- **Tolerant Machine-ID Matching**: Licence verification now accepts any valid local machine identifier (SMBIOS UUID via PowerShell, WMIC fallback, or hostname composite). A temporarily unavailable detection method no longer triggers a false "licence is for a different computer" error.

### Fixed
- **Settings silently reset after update**: Fixed a critical bug where a settings file edited in Windows Notepad (UTF-8 BOM) — or containing a `%` character in any value — was replaced with defaults on the first launch after an update. The file is now read with BOM support and without interpolation, and the original is preserved as `.bak` / `.corrupted.bak` before any rewrite.
- **Configuration path consistency**: `load_app_config()` and `save_app_config()` now use the same absolute path in the application folder, independent of the working directory.
- **Update process safety**:
  - Downloaded installers are verified against the expected size — truncated downloads are rejected before anything is modified.
  - Failed updates now roll back completely, including restoring the launcher executable.
  - Custom prompt profiles (`.ctp`/`.cop`) are explicitly preserved during updates.
  - The update batch no longer risks terminating unrelated processes (PID-reuse protection).

## [4.5.0] - 2026-08-18

### Added
- **Embedded Neural Voice-Over (TTS)**: Integrated offline neural speech synthesis powered by the **Supertonic 3** engine, running 100% locally on CPU (with AVX2 support) with zero API costs for voice generation.
- **4 Voice-Over Modes**:
  - **Voice-Over Only**: Plays spoken dialogue without on-screen subtitle boxes for distraction-free immersion.
  - **Voice-Over and Subtitles**: Simultaneous synchronized audio playback with floating subtitle overlay.
  - **Read Original Subtitles (No Translation)**: Reads on-screen dialogue aloud in its source language with zero translation API cost.
  - **None**: Traditional floating subtitle overlay only.
- **Voice-Over Optimised Translation Mode**: Added a dedicated translation style option that generates concise, punchy, and idiomatic phrasing specifically tailored for speech synthesis, cutting audio duration and reducing speech latency.
- **31 Supported Voice-Over Languages**: Added native multilingual voice synthesis support for 31 languages (English, Arabic, Bulgarian, Croatian, Czech, Danish, Dutch, Estonian, Finnish, French, German, Greek, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Latvian, Lithuanian, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish, Turkish, Ukrainian, and Vietnamese).
- **10 Natural Voice Styles & Controls**: 5 male and 5 female voices with pitch-neutral speed scaling (0.6x–2.0x), independent volume adjustment, and instant **▶ Test Voice** preview.
- **Typewriter Subtitle Support**: Added smart detection for gradual character-by-character subtitle animations to prevent fragmented speech playback.
- **Voice-Over Free Trial Mode**: Free tier includes 3 minutes of full voice-over functionality on every application launch; unlimited continuous voice-over unlocked with a PRO licence.

## [4.2.0] - 2026-08-08

### Added
- **Custom Prompt Profile Management System (`.ctp` & `.cop`)**: Complete redesign of prompt storage using dedicated Custom Translation Prompt (`.ctp`) and Custom OCR Prompt (`.cop`) profiles in the application root directory with UTF-8 BOM encoding.
- **Three-Button Prompt Workflow (`Load` / `Save` / `Save As`)**: Replaced basic save/reload controls with a flexible 3-button profile workflow for both Translation Prompt and OCR Prompt.
- **Custom GCT Modal Dialogs**: Integrated lightweight, high-DPI-scaled modal dialogs with GCT window branding (`PromptFileListDialog`, `PromptSaveAsDialog`) instead of generic system file pickers:
  - **Profile Selector (`Load`)**: Displays clean file names without extensions, pre-selects the active profile, supports instant double-click selection, right-click context menu, and keyboard deletion (`Del`).
  - **In-Dialog Profile Deletion (`Delete`)**: Integrated deletion with confirmation prompt and protection for default profiles (`custom_prompt.ctp`, `custom_ocr_prompt.cop`), automatically falling back to defaults if the active profile is removed.
  - **Smart Profile Creation (`Save As`)**: Enables creating new profiles with automatic extension normalization (e.g. `Witcher` and `Witcher.ctp` both resolve cleanly to `Witcher.ctp`), invalid character validation, and overwrite protection.
- **Active Profile Persistence & Live UI Indicators**: Active prompt files are saved to `ocr_translator_config.ini`, reloaded automatically on startup, and displayed dynamically in plain gray text next to the *Enabled* checkbox in the Custom Prompt tab.
- **Automatic Legacy Migration**: Seamlessly migrates legacy `custom_prompt.txt` and `custom_ocr_prompt.txt` files to `.ctp` and `.cop` formats on application launch.
- **Gemini 3.6 Flash Model Support**: Integrated Google's Gemini 3.6 Flash model for translation with reduced token consumption at $1.50/$7.50 per 1M tokens.
- **Gemini 3.5 Flash-Lite Model Support**: Integrated Google's fastest, lowest-cost Gemini 3.5 model for high-throughput translation and OCR (with Medium and Low media resolution profiles) at $0.30/$2.50 per 1M tokens.
- **Gemma 4 26B A4B Priority Tier (DeepInfra)**: Added dedicated Priority service tier model option for Translation and OCR with `service_tier: "priority"` ($0.105/$0.51 per 1M tokens).

### Changed
- **Adaptive Gemini API Configuration**: Backend automatically tailors `GenerateContentConfig` to model version. For Gemini 3.5+ models (Gemini 3.6 Flash, Gemini 3.5 Flash-Lite), deprecated sampling parameters (`temperature`, `top_p`, `top_k`, `candidate_count`) are automatically excluded in accordance with Google API specifications, while enforcing `thinking_level="minimal"`.
- **Legacy Gemini 3.x Parameter Cleanup**: Removed unsupported `candidate_count` parameter from Gemini 3.0/3.1 configuration while preserving temperature controls.
- **OCR Temperature Logic**: Temperature configuration in Gemini OCR is now applied conditionally, preventing deprecated parameter errors on 3.5+ models.
- **DeepInfra Priority Service Tier Architecture**: Automated dynamic detection of Priority models in `deepinfra_models.csv` (any model containing "Priority" in its name automatically injects `extra_body={"service_tier": "priority"}`).

## [4.1.2] - 2026-06-15

### Fixed
- **Windows Dark Mode Text Visibility**: Fixed an issue where labels, checkbox text, and input fields had white text that became invisible on white/light blue backgrounds when Windows was set to Dark Mode. The application styling has been updated to explicitly enforce dark text colors, ensuring the user interface looks identical and remains fully readable in both light and dark operating system themes.

## [4.1.1] - 2026-06-03

### Added
- **Gemini 3.5 Flash Support (Beta)**: Added Google's Gemini 3.5 Flash model for translation. Currently disabled (Beta); can be manually enabled by editing `gemini_models.csv`.
- **DeepSeek & Qwen Models Support (Beta)**: Added backend support for DeepSeek V4 (Pro/Flash) and Qwen3-VL (30B/235B) models via DeepInfra. Currently disabled; can be manually enabled by editing `deepinfra_models.csv`.
- **Gemma Temperature Configuration**: Added customizable temperature parameters for Gemma/DeepInfra models in the configuration file.

### Changed
- **Launcher Rewritten in C**: Completely rewrote the application launcher in C to prevent false positive Windows Defender warnings.
- **Asynchronous Caching & Logging**: Implemented asynchronous background writing for file caches and log files to eliminate disk I/O blocking.
- **DeepInfra Platform Transition**: Renamed Gemma cache/log files and statistics tabs to DeepInfra (e.g., `deepinfra_cache.txt`, `DeepInfra_OCR_Short_Log.txt`) to reflect support for multiple DeepInfra-hosted models.
- **WebP Quality for OCR**: Increased WebP capture quality settings for improved AI OCR text recognition.
- **Gemini Temperature Adjustment**: Set default temperature for Gemini models to `1.00`.
- **Manual Asset Optimization**: Replaced PNG screenshots with optimized WebP files in the manual directory.

### Fixed
- **Words Per Minute Decimal Formatting**: Fixed the WPM tracking stat to display exactly two decimal places.
- **Shortcut Double Redefinition**: Resolved a bug allowing a key combination to be bound twice during shortcut customization.
- **Zombie Session Rejection**: Added checks to automatically reject translation outputs from aborted ("zombie") screenshot loops.
- **DeepInfra Missing Key Dialog**: Added a warning dialog if a DeepInfra model is selected without an API key configured.

## [4.1.0] - 2026-05-13

### Added
- **Gemma 4 (DeepInfra) Support**: Full integration of the Gemma 4 26B A4B model through DeepInfra. Offers a high-performance budget alternative to Gemini with lower costs and fast OCR responsiveness.
- **DeepInfra Cost Tracking**: Real-time token-level analytics and cost monitoring for the DeepInfra API.
- **Show API Keys Toggle**: Added a convenient checkbox in the header area to quickly show or hide all API keys (Gemini, DeepInfra, DeepL).
- **UI Indicators**: Added (G) markers to the Shortcuts tab for clear identification of global hotkeys.

### Changed
- **Dual Shortcut System**: Redesigned hotkey architecture to distinguish between **Global (G)** shortcuts (active during gameplay) and **Local** shortcuts (active only when the app is in focus).

## [4.0.2] - 2026-05-09

### Added
- **User-Definable Hotkeys**: All global shortcuts can now be fully customized through the new Shortcuts tab.
- **Enhanced System Integration**: Added "Forbidden Shortcuts" validation to prevent conflicts with critical Windows operations (e.g., Alt+F4).

### Fixed
- Minor GUI Fixes.

## [4.0.1] - 2026-05-04

### Added
- **Mouse Click-Through Support**: Overlays now become transparent to mouse input during translation sessions. This prevents accidental focus loss in games and allows seamless interaction with the game world while translation is active.

## [4.0.0] - 2026-05-02

### Added
- **Complete Architectural Redesign**: Application rebuilt from the ground up with a brand-new engine for superior responsiveness and stability.
- **Dual Interface Modes**:
  - **Simple Mode**: Streamlined, hassle-free operation with auto-detection.
  - **Custom Mode**: Granular control over all advanced parameters.
- **PRO Feature Set**:
  - **Find Subtitles**: Automated screen scanning to detect and lock onto subtitle areas.
  - **Target on Source**: Immersive overlay that places translations directly on top of original subtitles.
  - **Scan Wider**: Adaptive capture area expansion to prevent text truncation.
  - **OCR Prompt**: Custom AI instructions to filter HUD elements or speaker names during recognition.

### Changed
- **API-Only Architecture**: Fully transitioned to a state-of-the-art AI-driven workflow (requires Gemini API key).
- **Branding**: Shifted to a professional "PRO" licensing model for advanced functionality.

### Removed
- **Legacy Offline Engines**: Retired Tesseract OCR and MarianMT translation to maintain high-quality AI standards.
- **Streamlined Providers**: Removed OpenAI and Google Translate support to focus on the most effective and cost-efficient engines.

## [3.9.5] - 2026-02-19

### Added
- **Custom Prompt Support**: New feature allowing users to define specific instructions (prompts) for Gemini, OpenAI, and DeepL translation services.
  - Enhances translation quality by providing style, persona, and contextual hints.
  - Useful for maintaining terminology consistency and narrative tone.
  - New "Custom Prompt" tab in the GUI for easy management.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A

## [3.9.0] - 2026-02-11

### Added
- **Gemini 3 Flash Support**: Added Google's latest Gemini 3 Flash model for translation and OCR
  - Uses `thinking_level="MINIMAL"` configuration optimised for fast, accurate translations
  - Excellent cultural and idiomatic adaptation (e.g., Czech "Trhani z Nemanic" → English "Ragtag nobodies from Nowhere")
  - Pricing: $0.50 per 1M input tokens, $3.00 per 1M output tokens

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A

## [3.8.0] - 2025-11-20

### Added
- **DeepL Minority Language Support (Beta)**: Added support for over 70 new minority and regional languages via DeepL API.
  - Includes languages such as Welsh, Irish, Breton, Basque, Catalan, Corsican, Occitan, Quechua, Guarani, Aymara, Maori, Sanskrit, Latin, and Esperanto.
  - Note: These languages are currently in Beta status within DeepL, so translation quality may vary.

## [3.7.0] - 2025-10-04

### Added
- **DeepL Translation Context Window Support**: Enhanced DeepL translation with context awareness for improved grammar and meaning
  - Configurable context window supporting up to 3 previous subtitles for narrative coherence
  - Context usage does not count towards DeepL's free translation character limit
  - Dedicated detailed logging system in `DeepL_Translation_Long_Log.txt` file for complete translation tracking
  - Context window improves pronoun resolution and grammatical agreement between consecutive subtitles
- **Updated Gemini Model Support**: Added latest Gemini models with improved performance characteristics
  - Gemini 2.5 Flash (gemini-2.5-flash-preview-09-2025) with good translation quality and lower latency
  - Gemini 2.5 Flash-Lite (gemini-2.5-flash-lite-preview-09-2025) optimised for OCR with reduced latency
  - Gemini 2.0 Flash remains slightly better for translation quality with more than six times lower output cost than Gemini 2.5 Flash
- **Experimental Line Break Preservation**: Optional feature to maintain original line breaks in OCR and translation output
  - Works best with Gemini models for consistent line break handling
  - Less consistent results with GPT models and DeepL
  - Recommended to keep disabled for most scenarios but helpful for certain dialogue scenes without initial dashes

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A

## [3.6.0] - 2025-09-14

### Added
- **OpenAI API Translation and OCR Support**: Complete integration with OpenAI's translation services providing advanced AI-powered translation capabilities
  - Support for multiple OpenAI models: GPT-4.1 Mini, GPT-4.1 Nano, and GPT-5 Nano
  - Comprehensive API call logging with detailed token usage and cost tracking
  - Dynamic model configuration through CSV-based management system
  
### Changed
- **Enhanced Translation and OCR Provider Architecture**: Expanded translation and OCR workflows to support OpenAI alongside existing Gemini, DeepL, Google Translate, and MarianMT providers

### Fixed
- N/A

### Removed
- N/A

## [3.5.8] - 2025-08-29

### Added
- **Auto-Update System**: Complete auto-update functionality accessible through "Check for Updates" button in the About tab
  - GitHub API integration for checking latest releases automatically
  - Simple one-click update process with progress tracking
  - Safe update application with user file preservation
  - Staging system for secure update downloads and installation
- **Target Window Font Type Selection**: Enhanced typography customisation allowing selection of any Windows system font for translation display
  - Expanded beyond the previous default Arial font limitation
  - Access to complete Windows font library for personalised translation appearance
  - Improved readability options to suit individual preferences and visual requirements
- **Independent Opacity Controls**: Granular transparency management for enhanced translation window customisation
  - Separate background and text opacity sliders providing independent control (0.0 to 1.0 range)
  - Replaced previous fixed 0.85 opacity preset with flexible user-defined transparency levels
  - Enhanced visual integration allowing translation windows to blend seamlessly with any background content

### Changed
- **Improved Subtitle Display for Dialogs**: Enhanced formatting of conversational subtitles with proper line breaks
  - Previous format: `   - How are you? - Fine.    `  
  - New format with proper line separation:
    ```
        - How are you?
        - Fine.                 
    ```
  - Better readability for dialog-heavy content like games and movies

### Fixed
- N/A

### Removed
- N/A

## [3.5.7] - 2025-08-22

### Added
- N/A

### Changed
- **Translation Window Migration to PySide6**: Replaced tkinter-based translation window with PySide6 implementation for superior RTL language support
  - Migrated from tkinter to Qt6-based translation overlays for improved right-to-left text rendering
  - Implemented hybrid RTL architecture combining native Qt support (primary) with fallback tkinter processing
  - Enhanced RTL text display for Arabic, Hebrew, and Persian languages with proper character positioning
  - Improved RTL punctuation handling and bidirectional text flow using Qt's native capabilities
  - Maintained full backward compatibility with automatic fallback when PySide6 unavailable

### Fixed
- **RTL Text Display Issues**: Resolved unreliable RTL support in tkinter translation windows
  - Fixed Hebrew word wrapping issues with native Qt RTL rendering
  - Corrected punctuation positioning problems in right-to-left languages
  - Eliminated manual text repositioning requirements through Qt's bidirectional text algorithm

### Removed
- N/A

## [3.5.6] - 2025-08-17

### Added
- N/A

### Changed
- N/A

### Fixed
- **Translation Cache Duplicate Detection Bug**: Fixed incorrect duplicate detection logic in the file cache system that was preventing translations of the same source text to different target languages from being saved
  - Previously, the cache only checked if the source text was identical, ignoring the language pair
  - Now correctly checks both the source text AND the language pair (source→target) before treating an entry as a duplicate
  - Ensures that translating the same source text to different target languages (e.g., English→French and English→Italian) are both properly saved to cache files
  - Affects all translation providers that use file caching (Gemini, Google Translate, DeepL)

### Removed
- N/A

## [3.5.5] - 2025-08-17

### Added
- Added Persian language support to the Gemini API and Google Translate translation services.
- Enhanced text display formatting for right-to-left (RTL) languages with improved punctuation positioning.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A

## [3.5.3] - 2025-08-13

### Added
- **Network Resilience System**: A comprehensive solution to prevent Windows network stack corruption that caused API delays to increase after extended use
  - Circuit Breaker Pattern: Automatically detects network degradation (>3s calls or failures) and forces a client refresh when issues are detected.
  - Periodic Client Refresh: Proactively refreshes the Gemini client every 30 minutes or after 100 API calls to prevent connection staleness.
  - Connection Cleanup: Scheduled maintenance every 20 minutes to clear connection pools and prevent the accumulation of stale connections.
  - DNS Cache Management: Hourly system-level DNS cache flushing (`ipconfig /flushdns`) to address Windows network stack issues.
  - This self-healing behavior eliminates the need for PC restarts to restore performance.

### Changed
- **API Logging Performance Optimization**: Eliminated an O(n) scaling issue in cumulative statistics calculation that caused increasing delays during extended use
  - Replaced file-based cumulative totals lookup with an efficient in-memory cache for OCR and translation operations.
  - Prevents log file reading overhead that grew progressively slower as usage history accumulated.
  - Maintains sub-second logging performance regardless of the application's runtime duration.

### Fixed
- N/A

### Removed
- N/A

## [3.5.2] - 2025-08-05

### Fixed
- **OCR Thread Artificial Delay Elimination**: Important fix for minor bug causing compound translation delays
  - Eliminated unnecessary artificial sleep intervals in Gemini OCR thread processing
  - Fixed issue where OCR thread was artificially pausing between processing queued images, even when work was available
  - Resolved compound delay problem where adaptive scan interval increases were being applied twice (once in capture thread, once in OCR thread)
  - Restores consistent ~2-second translation performance, eliminating scenarios where delays could extend to 3+ seconds
  - Maintains proper natural rate limiting through API response times and thread pool capacity limits
- **Concurrent Call Limits Optimization**: Improved system stability and performance under load
  - Reduced maximum concurrent OCR calls from 10 to 8 for better resource management
  - Reduced maximum concurrent translation calls from 8 to 6 to prevent API saturation
  - Lowered OCR overload detection threshold from >7 to >5 active calls for more responsive load balancing
  - Updated thread pool sizes to match new concurrent call limits for optimal performance
- **503 Error Suppression**: Enhanced user experience during API overload scenarios
  - Added intelligent suppression of "503 UNAVAILABLE" errors from translation window display
  - Errors are still logged for debugging purposes but hidden from end users
  - Application continues working normally when Gemini API recovers from temporary overload

### Changed
- **Adaptive Load Balancing**: More responsive system load detection and management
  - OCR overload detection now triggers at >5 active calls instead of >7 for earlier intervention
  - Improved load recovery threshold remains at <5 active calls for stable operation
  - Enhanced system responsiveness during high API usage periods

### Added
- N/A

### Removed
- **Redundant OCR Thread Delays**: Removed unnecessary artificial sleep intervals that were compounding translation delays

## [3.5.1] - 2025-08-03

### Fixed
- **Gemini OCR Performance Issue**: Fixed client initialization overhead causing OCR timeout and translation failures
  - Resolved issue where successful OCR results were discarded due to timeout limits
  - Implemented automatic Gemini client initialization for OCR operations using the same proven pattern as translation
  - Ensures reliable OCR-to-translation pipeline for all Gemini OCR operations
- **Tesseract Path Validation Error with Gemini OCR**: Fixed application startup and translation errors when Gemini OCR is selected
  - Resolved "Tesseract path invalid!" error that occurred even when Tesseract was not needed
  - Implemented conditional Tesseract path validation only when Tesseract OCR is actually selected
  - Eliminates unnecessary Tesseract dependency checks during Gemini OCR operations
  - Improves application performance by avoiding redundant Tesseract operations when using Gemini OCR

### Changed
- N/A

### Added
- **About Tab Enhancement**: Added current version number and release date display to the About tab for better version tracking

### Removed
- N/A

## [3.5.0] - 2025-08-01

### Added
- **Multiple Gemini Models Support**: Dynamic configuration system for flexible Gemini model selection
  - CSV-based model configuration (`resources/gemini_models.csv`) for easy customization
  - Separate model selection for OCR and translation operations
  - Support for Gemini 2.0 Flash, Gemini 2.0 Flash-Lite, Gemini 2.5 Flash, and Gemini 2.5 Flash-Lite
  - Dynamic cost management that automatically updates based on selected models
- **Enhanced Model Recommendations**: Performance-optimized model selection guidance
  - Gemini 2.5 Flash-Lite recommended for speed (fast-changing subtitles < 1 second)
  - Gemini 2.0 Flash recommended for superior OCR accuracy and idiomatic translations (longer subtitles)
- **Comprehensive OCR Testing Results**: Detailed model comparison data showing Gemini 2.0 models' superior performance
  - Test results demonstrate significantly better OCR accuracy across multilingual content
  - Evidence-based recommendations for optimal model selection

### Changed
- **API Library Migration**: Upgraded from `google.generativeai` to `google.genai` library for improved performance and stability
- **Optimized Threading**: Enhanced OCR and translation thread performance for faster processing and reduced latency
- **Improved Model Management**: Centralized Gemini model configuration through GeminiModelsManager class
- **Dynamic Model Selection**: Models available in UI dropdowns are now dynamically loaded from CSV configuration

### Fixed
- N/A

### Removed
- N/A

## [3.0.1] - 2025-07-24

### Added
- Enhanced debugging and logging capabilities for better troubleshooting in compiled versions
- Comprehensive library availability detection and import status reporting

### Changed
- **Updated Gemini Model**: Default Gemini model name changed from `gemini-2.5-flash-lite-preview-06-17` to `gemini-2.5-flash-lite` (stable release)
  - Provides enhanced stability and reliability with Google's official stable model
  - Automatic upgrade for existing users upon restart
- Improved error handling and exception reporting throughout the application
- Enhanced PyInstaller compilation configuration for better dependency inclusion

### Fixed
- **Critical DeepL Translation Bug**: Fixed "cannot access local variable 'e'" error that occurred when enabling DeepL translation for the first time
  - Previously required disabling and re-enabling translation to work correctly
  - Now works correctly on first attempt without workarounds
- **MarianMT Compilation Issue**: Resolved missing MarianMT translation model in compiled version
  - MarianMT was missing from Translation Model dropdown in compiled applications
  - Fixed by including `unittest.mock` dependency required by transformers library
  - MarianMT now properly available in both Python and compiled versions

### Removed
- N/A

## [3.0.0] - 2025-07-20

### Added
- **Gemini OCR - Premium Text Recognition**: Revolutionary AI-powered OCR using Gemini 2.5 Flash-Lite model for superior accuracy in challenging subtitle scenarios
  - Exceptional OCR quality with outstanding cost-to-quality ratio (~$0.00004 per screenshot)
  - 37.5 times more cost-effective than Google Cloud Vision API while delivering superior results
  - Handles complex backgrounds, low-contrast text, stylized fonts, and motion blur that confuse traditional OCR
  - Unique gaming translation solution combining premium AI OCR with real-time subtitle translation
- **API Usage Monitoring Tab**: Comprehensive cost tracking and usage analytics for all API services
  - Real-time cost monitoring for Gemini OCR and Translation services
  - Detailed statistics with rough cost estimates and performance metrics
  - Export functionality for usage data (CSV/TXT formats)
  - DeepL free usage tracking integration
- **Extended Context Window**: Expanded sliding history window support from 2 to 5 previous subtitles
  - Enhanced narrative coherence and grammatical consistency for longer conversations
  - Improved support for Asian languages that rely heavily on contextual understanding
  - Better pronoun resolution and character voice consistency

### Changed
- Enhanced OCR model selection with Gemini API as premium option alongside traditional Tesseract OCR
- Improved translation context awareness with configurable sliding window (0-5 previous subtitles)
- Updated user interface to accommodate new Gemini OCR configuration options and API usage monitoring

### Fixed
- N/A

### Removed
- N/A

## [2.0.0] - 2025-07-07

### Added
- **Gemini 2.5 Flash-Lite Integration**: Revolutionary AI-powered translation with advanced context awareness and cost-effectiveness
  - Context-aware translation with configurable sliding window (0-2 previous subtitles) for narrative coherence
  - Intelligent OCR error correction that automatically fixes garbled input text
  - Exceptional cost-effectiveness: translate massive projects like The Witcher 3 for under $5
  - Built-in real-time cost tracking with token usage analytics and cumulative cost monitoring
  - Detailed API call logging with complete transparency (`Gemini_API_call_logs.txt`)
  - Advanced file caching system (`gemini_cache.txt`) for reduced API costs
  - Superior translation quality with context understanding for dialogue flow and character consistency
- **DeepL Free Usage Tracker**: Monitor your monthly free quota consumption with real-time tracking in the Settings tab
  - Displays current usage against the 500,000 character monthly limit for DeepL API Free accounts
  - Helps users optimize their free tier usage and avoid unexpected charges

### Changed
- Enhanced translation provider selection with Gemini API as the recommended default option
- Improved cost monitoring and usage analytics across all translation services
- Updated user interface to accommodate new Gemini-specific configuration options

### Fixed
- N/A

### Removed
- N/A

## [1.1.0] - 2025-06-26

### Added
- MarianMT English-to-Polish language pair support: Downloads model from Tatoeba repository and converts it using the official conversion script, as this model is unavailable on Hugging Face
- Batch mode translation for MarianMT multi-sentence processing: Replaces multi-threading approach with native batch processing for improved performance

### Changed
- MarianMT translation architecture: Switched from multi-threaded sentence processing to efficient batch processing, providing faster translation, lower memory usage, reduced CPU overhead, and better GPU utilization while maintaining identical translation quality

### Fixed
- N/A

### Removed
- N/A

## [1.0.0] - 2025-06-20

### Added
- Initial public release
- Three translation methods: Google Translate API, DeepL API, and MarianMT
- Customisable source and target overlay windows
- Real-time OCR and translation
- Multiple image preprocessing modes
- Adjustable OCR confidence and stability thresholds
- Translation caching to improve performance
- Keyboard shortcuts for common actions
- Comprehensive logging and debugging features

### Fixed
- N/A (initial release)

### Changed
- N/A (initial release)

### Removed
- N/A (initial release)
