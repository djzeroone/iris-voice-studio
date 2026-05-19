# Nabu Voice Studio — Data Models & Contracts

Date: 2026-05-19
Status: Gate 2 draft
For: Alex / engineering handoff

## Kotlin Data Classes

### DeviceProfile

```kotlin
data class DeviceProfile(
    val apiLevel: Int,                    // android.os.Build.VERSION.SDK_INT
    val cpuAbi: String,                   // Build.SUPPORTED_ABIS[0]
    val cpuAbis: List<String>,            // all supported ABIs
    val ramMb: Long,                      // total RAM
    val freeStorageMb: Long,              // free internal storage
    val deviceModel: String,              // Build.MODEL
    val deviceManufacturer: String,       // Build.MANUFACTURER
    val onnxAvailable: Boolean,           // try loading ONNX Runtime
    val nnapiAvailable: Boolean,          // Neural Networks API check
    val collectedAt: Long                 // System.currentTimeMillis()
)
```

### ModelProfile (from catalog)

```kotlin
data class ModelProfile(
    val id: String,                       // "nabu-balanced-v1"
    val displayName: String,              // "Nabu Balanced Voice"
    val qualityTier: String,              // "balanced" | "lite" | "studio"
    val supportedAbis: List<String>,
    val minApiLevel: Int,
    val minRamMb: Long,
    val minStorageMb: Long,
    val downloadSizeMb: Long,
    val installedSizeMb: Long,
    val checksumSha256: String,
    val downloadUrl: String,
    val voicePresets: List<String>,       // preset IDs bundled with this model
    val recommendationCopy: String        // one-line reason for recommendation UI
)
```

### ModelCatalog

```kotlin
data class ModelCatalog(
    val version: Int,
    val models: List<ModelProfile>
) {
    fun compatibleModels(device: DeviceProfile): List<ModelProfile> =
        models.filter { it.isCompatibleWith(device) }
}

fun ModelProfile.isCompatibleWith(device: DeviceProfile): Boolean =
    device.cpuAbi in supportedAbis &&
    device.apiLevel >= minApiLevel &&
    device.ramMb >= minRamMb &&
    device.freeStorageMb >= installedSizeMb * 1.5
```

### RecommendationResult

```kotlin
data class RecommendationResult(
    val compatible: Boolean,
    val recommended: ModelProfile?,       // null if none compatible
    val reason: String                    // user-facing one-liner
)
```

### OnboardingState

```kotlin
data class OnboardingState(
    val completed: Boolean = false,
    val currentStep: OnboardingStep = OnboardingStep.WELCOME,
    val isLocalOnly: Boolean = false,
    val deviceProfile: DeviceProfile? = null,
    val selectedModelId: String? = null,
    val downloadProgress: Float = 0f,     // 0.0 to 1.0
    val downloadPhase: DownloadPhase = DownloadPhase.IDLE,
    val accountCreated: Boolean = false,
    val marketingConsent: Boolean = false
)

enum class OnboardingStep {
    WELCOME, ACCOUNT, DEVICE, MODEL, DOWNLOAD, READY, DONE
}

enum class DownloadPhase {
    IDLE, DOWNLOADING, VERIFYING, INSTALLING, ERROR
}
```

### UserAccount

```kotlin
data class UserAccount(
    val userId: String,
    val email: String,
    val firstName: String?,
    val marketingConsent: Boolean,
    val createdAt: Long,
    val onboardingCompletedAt: Long?
)
```

### UserPreferences

```kotlin
data class UserPreferences(
    val userId: String?,                  // null for local-only
    val selectedModelId: String?,         // installed model
    val defaultVoiceId: String?,          // "sarah-warm"
    val defaultSpeed: Float = 1.0f,
    val locale: String = "en-US",
    val onboardingCompleted: Boolean = false,
    val marketingConsent: Boolean = false,
    val lastSyncedAt: Long? = null,
    val syncPending: Boolean = false
)
```

### NarrationProject (Phase 1-2)

```kotlin
data class NarrationProject(
    val id: String,                       // UUID
    val title: String,
    val sourceType: SourceType,
    val sourceUri: String?,               // file URI or URL
    val extractedText: String,
    val chunks: List<String>,
    val selectedVoiceId: String?,         // "sarah-warm" etc
    val speed: Float = 1.0f,
    val generationStatus: GenerationStatus = GenerationStatus.IDLE,
    val progressPercent: Float = 0f,
    val outputFilePath: String?,          // generated audio path
    val outputFormat: String?,            // "wav" | "mp3"
    val createdAt: Long,
    val updatedAt: Long
)

enum class SourceType {
    PASTED_TEXT, PDF, EPUB, ARTICLE_LINK, TXT
}

enum class GenerationStatus {
    IDLE, GENERATING, COMPLETED, FAILED, CANCELLED
}
```

### VoicePreset

```kotlin
data class VoicePreset(
    val id: String,                       // "sarah-warm"
    val displayName: String,              // "Sarah"
    val styleLabel: String,               // "Warm"
    val avatarAsset: String?,             // drawable resource or asset path
    val previewSampleAsset: String?,      // bundled preview audio or generated
    val engineKey: String,                // "kokoro" | "supertonic" | "soprano"
    val engineConfig: Map<String, String>, // engine-specific settings
    val defaultSpeed: Float = 1.0f,
    val requiresModelId: String?,         // model this preset depends on
    val offlineAvailable: Boolean = true  // true when model is installed
)
```

### DownloadState

```kotlin
data class DownloadState(
    val modelId: String,
    val phase: DownloadPhase = DownloadPhase.IDLE,
    val progressPercent: Float = 0f,
    val downloadedBytes: Long = 0,
    val totalBytes: Long = 0,
    val errorMessage: String? = null,
    val retryCount: Int = 0
)
```

## API Contracts

### Account API

Base URL: configurable, defaults to `https://api.nabuvocie.studio/v1`

#### POST /account

Create a new account.

Request:
```json
{
  "email": "user@example.com",
  "password": "hunter2min8chars",
  "firstName": "Dustin",
  "marketingConsent": true
}
```

Response 201:
```json
{
  "userId": "u_abc123",
  "token": "jwt...",
  "preferences": {
    "selectedModelId": null,
    "defaultVoiceId": null,
    "defaultSpeed": 1.0,
    "locale": "en-US",
    "onboardingCompleted": false,
    "marketingConsent": true
  }
}
```

Response 409:
```json
{
  "error": "email_exists",
  "message": "This email already has an account."
}
```

Response 422:
```json
{
  "error": "validation_error",
  "fields": {
    "email": "Enter a valid email address",
    "password": "Use at least 8 characters"
  }
}
```

#### POST /account/signin

Request:
```json
{
  "email": "user@example.com",
  "password": "hunter2min8chars"
}
```

Response 200:
```json
{
  "userId": "u_abc123",
  "token": "jwt...",
  "preferences": { ... }
}
```

Response 401:
```json
{
  "error": "invalid_credentials",
  "message": "Email or password is incorrect."
}
```

#### PUT /account/preferences

Auth: Bearer token

Request:
```json
{
  "selectedModelId": "nabu-balanced-v1",
  "defaultVoiceId": "sarah-warm",
  "defaultSpeed": 1.0,
  "locale": "en-US",
  "onboardingCompleted": true,
  "marketingConsent": true
}
```

Response 200:
```json
{
  "ok": true
}
```

All preference fields are optional. Send only what changed.

#### GET /account/preferences

Auth: Bearer token

Response 200:
```json
{
  "selectedModelId": "nabu-balanced-v1",
  "defaultVoiceId": "sarah-warm",
  "defaultSpeed": 1.0,
  "locale": "en-US",
  "onboardingCompleted": true,
  "marketingConsent": true,
  "lastUpdated": 1716151200000
}
```

### Model Catalog Endpoint (future)

For MVP, the model catalog is bundled as a JSON asset. Post-MVP, it can be fetched:

GET `https://api.nabuvocie.studio/v1/models/catalog`

Response 200:
```json
{
  "version": 1,
  "minAppVersion": "1.0.0",
  "models": [
    {
      "id": "nabu-balanced-v1",
      "displayName": "Nabu Balanced Voice",
      "qualityTier": "balanced",
      "supportedAbis": ["arm64-v8a", "armeabi-v7a"],
      "minApiLevel": 26,
      "minRamMb": 3000,
      "minStorageMb": 600,
      "downloadSizeMb": 420,
      "installedSizeMb": 510,
      "checksumSha256": "abc123...",
      "downloadUrl": "https://cdn.nabuvocie.studio/models/balanced-v1.bundle",
      "voicePresets": ["sarah-warm", "david-pro", "emily-friendly"],
      "recommendationCopy": "Natural quality that fits your phone's storage and runs smoothly offline."
    }
  ]
}
```

## Local Storage Schemas

### SharedPreferences / DataStore keys

```
pref_onboarding_completed: boolean
pref_is_local_only: boolean
pref_selected_model_id: string
pref_default_voice_id: string
pref_default_speed: float
pref_locale: string
pref_marketing_consent: boolean
pref_wifi_only_download: boolean
pref_account_user_id: string  (null if local-only)
pref_account_token: string    (null if local-only)
pref_sync_pending: boolean
pref_last_sync_timestamp: long
```

### InstalledModel (Room or SQLite)

```kotlin
@Entity(tableName = "installed_models")
data class InstalledModel(
    @PrimaryKey val modelId: String,
    val installedPath: String,
    val installedSizeBytes: Long,
    val checksumVerified: Boolean,
    val installedAt: Long
)
```

## Recommendation Algorithm (Kotlin pseudocode)

```kotlin
class ModelRecommendationService(
    private val catalog: ModelCatalog
) {
    fun recommend(device: DeviceProfile): RecommendationResult {
        val compatible = catalog.compatibleModels(device)

        if (compatible.isEmpty()) {
            return RecommendationResult(
                compatible = false,
                recommended = null,
                reason = "No voice model supports this device yet."
            )
        }

        // MVP: one model only, return it directly
        if (compatible.size == 1) {
            return RecommendationResult(
                compatible = true,
                recommended = compatible.first(),
                reason = compatible.first().recommendationCopy
            )
        }

        // Future: multiple models → sort by quality tier, then smallest installed size
        val tierOrder = mapOf("studio" to 3, "balanced" to 2, "lite" to 1)
        val sorted = compatible.sortedWith(
            compareByDescending<ModelProfile> { tierOrder[it.qualityTier] ?: 0 }
                .thenBy { it.installedSizeMb }
        )

        return RecommendationResult(
            compatible = true,
            recommended = sorted.first(),
            reason = sorted.first().recommendationCopy
        )
    }
}
```

## Device Profiling (Kotlin pseudocode)

```kotlin
class DeviceProfiler(private val context: Context) {

    fun collect(): DeviceProfile {
        val activityManager = context.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
        val memInfo = ActivityManager.MemoryInfo()
        activityManager.getMemoryInfo(memInfo)

        val stat = StatFs(Environment.getDataDirectory().absolutePath)
        val freeStorage = stat.availableBytes / (1024 * 1024)

        return DeviceProfile(
            apiLevel = Build.VERSION.SDK_INT,
            cpuAbi = Build.SUPPORTED_ABIS.firstOrNull() ?: "unknown",
            cpuAbis = Build.SUPPORTED_ABIS.toList(),
            ramMb = memInfo.totalMem / (1024 * 1024),
            freeStorageMb = freeStorage,
            deviceModel = Build.MODEL,
            deviceManufacturer = Build.MANUFACTURER,
            onnxAvailable = checkOnnxAvailable(),
            nnapiAvailable = checkNnapiAvailable(),
            collectedAt = System.currentTimeMillis()
        )
    }

    private fun checkOnnxAvailable(): Boolean {
        return try {
            // Attempt to load ONNX Runtime library
            System.loadLibrary("onnxruntime")
            true
        } catch (e: UnsatisfiedLinkError) {
            false
        }
    }

    private fun checkNnapiAvailable(): Boolean {
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            // NNAPI is available on API 28+
            true
        } else {
            false
        }
    }
}
```

## Download Manager (Kotlin pseudocode)

```kotlin
class ModelDownloadManager(
    private val context: Context,
    private val modelRegistry: ModelRegistry,
    private val prefsRepo: PreferencesRepository
) {
    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())

    fun download(
        model: ModelProfile,
        onProgress: (DownloadState) -> Unit
    ): Flow<DownloadState> = callbackFlow {
        val state = DownloadState(
            modelId = model.id,
            phase = DownloadPhase.DOWNLOADING
        )
        trySend(state)

        val destFile = File(context.filesDir, "models/${model.id}.bundle")
        destFile.parentFile?.mkdirs()

        // Download
        var downloadedBytes = 0L
        try {
            downloadFile(model.downloadUrl, destFile) { progress ->
                downloadedBytes = progress
                trySend(state.copy(
                    progressPercent = progress.toFloat() / model.downloadSizeMb / 1024 / 1024,
                    downloadedBytes = progress,
                    totalBytes = model.downloadSizeMb * 1024 * 1024
                ))
            }
        } catch (e: Exception) {
            trySend(state.copy(
                phase = DownloadPhase.ERROR,
                errorMessage = e.message,
                retryCount = state.retryCount + 1
            ))
            close(e)
            return@callbackFlow
        }

        // Verify
        trySend(state.copy(phase = DownloadPhase.VERIFYING))
        val verified = verifyChecksum(destFile, model.checksumSha256)
        if (!verified) {
            destFile.delete()
            trySend(state.copy(
                phase = DownloadPhase.ERROR,
                errorMessage = "Download was corrupted.",
                retryCount = state.retryCount + 1
            ))
            close()
            return@callbackFlow
        }

        // Install
        trySend(state.copy(phase = DownloadPhase.INSTALLING))
        modelRegistry.register(
            InstalledModel(
                modelId = model.id,
                installedPath = destFile.absolutePath,
                installedSizeBytes = destFile.length(),
                checksumVerified = true,
                installedAt = System.currentTimeMillis()
            )
        )
        prefsRepo.setSelectedModelId(model.id)

        trySend(state.copy(phase = DownloadPhase.INSTALLING, progressPercent = 1f))
        close()
    }

    fun retry(model: ModelProfile, onProgress: (DownloadState) -> Unit): Flow<DownloadState> =
        download(model, onProgress)
}
```

## Architecture Notes for Alex

What to build in the `voicestudio` package:

```
app/src/main/java/com/mewmix/nabu/voicestudio/
├── onboarding/
│   ├── OnboardingViewModel.kt       // owns OnboardingState, drives all 7 screens
│   ├── WelcomeScreen.kt             // S0
│   ├── CreateAccountScreen.kt       // S1
│   ├── DeviceCheckScreen.kt         // S2
│   ├── ChooseModelScreen.kt         // S3
│   ├── ModelDownloadScreen.kt       // S4
│   ├── ReadyScreen.kt               // S5
│   └── ImportContentScreen.kt       // S6 (main app entry)
├── data/
│   ├── DeviceProfile.kt
│   ├── DeviceProfiler.kt
│   ├── ModelProfile.kt
│   ├── ModelCatalog.kt              // loads from bundled JSON
│   ├── ModelRecommendationService.kt
│   ├── ModelDownloadManager.kt
│   ├── ModelRegistry.kt             // Room DB for installed models
│   ├── UserPreferences.kt
│   ├── PreferencesRepository.kt     // DataStore + sync queue
│   └── AccountApi.kt               // Retrofit interface
├── ui/
│   ├── theme/
│   │   └── VoiceStudioTheme.kt      // cream/peach/green palette
│   └── components/
│       ├── ProgressRail.kt
│       ├── VoicePreviewCard.kt
│       ├── ModelCard.kt
│       ├── ImportGridCard.kt
│       └── OfflineBadge.kt
└── VoiceStudioApplication.kt        // or integrate into existing Application class
```

Key principle: the existing Nabu internals (TTS engines, TextExtractor, DocumentReader) should be called through clean interfaces in the voicestudio package. Do not couple onboarding or voice presets directly to engine implementations.

The onboarding ViewModel should be the single source of truth for onboarding state. Each screen observes a subset of that state and emits events back to the ViewModel.
