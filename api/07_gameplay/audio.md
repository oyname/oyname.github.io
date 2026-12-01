# Audio

`addons/audio` · miniaudio

Sound sources on entities, a listener (usually on the camera), and one-shot sounds from
scripts. Supported formats: **WAV, MP3, OGG (Vorbis), FLAC**.

Requires `KROM_WITH_AUDIO=ON` (default). `engine_audio_data` (components, serialization)
is always built; `engine_audio` contains [miniaudio](https://github.com/mackron/miniaudio)
privately.

---

## Components

```cpp
struct AudioSourceComponent
{
    std::string clipPath;            // relative to the project's asset root
    float volume      = 1.f;
    float pitch       = 1.f;
    bool  loop        = false;
    bool  playOnStart = true;
    bool  spatial     = true;        // false: 2D (music, UI)
    float minDistance = 1.f;         // full volume up to this distance
    float maxDistance = 50.f;        // no further attenuation beyond
};

struct AudioListenerComponent { float volume = 1.f; };   // usually on the camera
```

In the editor, audio files appear in the asset browser and can be dragged onto an audio
source. Without a listener the scene is heard from the world origin.

---

## From scripts

| Function | Meaning |
|---|---|
| `ctx.PlayAudio(e)` | (re)start the entity's `AudioSourceComponent` |
| `ctx.StopAudio(e)` | stop it |
| `ctx.IsAudioPlaying(e)` | is it playing? |
| `ctx.PlayOneShot(path, volume)` | fire-and-forget 2D sound |
| `ctx.PlayOneShotAt(path, position, volume)` | fire-and-forget 3D sound at a position |

```cpp
void OnCollisionEnter(engine::script::IScriptContext& ctx, engine::EntityID) override
{
    ctx.PlayOneShotAt("Audio/impact.wav", ctx.GetWorldPosition(), 0.8f);
}
```

---

## Behavior

- Sources are loaded lazily; volume, pitch, loop and distances are applied every frame and
  sources follow their entity's world position.
- `playOnStart` sources start once when the scene starts.
- A file that fails to load is reported once and not retried until `clipPath` changes.
- Without an audio device the game runs silently (a warning is logged).

---

## Engine developers: `audio::AudioSystem`

```cpp
audio::AudioSystem audio;
audio.Initialize();                 // AudioSettings { noDevice, masterVolume }
audio.SetAssetRoot(assetRoot);
// every frame, after the TransformSystem:
audio.Update(world);
// scene change:
audio.StopAll();
```

Also `Play(e)`, `Stop(e)`, `IsPlaying(e)`, `PlayOneShot`, `PlayOneShotAt`,
`SetMasterVolume`. `noDevice = true` runs without output (tests, servers).
