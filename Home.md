Welcome to the Camera Shake Lib wiki! 

Here you will find quick setup guide and code examples for adding camera shake to your Fabric mods.

## Gradle Setup

Add the Modrinth Maven repository and the dependency in `build.gradle`

```groovy
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    implementation "maven.modrinth:camera-shake-lib:1.0.0"

    // optional: bundle inside your jar (skip this if you want users to download it separately)
    include(implementation("maven.modrinth:camera-shake-lib:1.0.0"))
}
```

Add the dependency in `fabric.mod.json`

```json
"depends": {
    "camera-shake-lib": ">=1.0.0"
}
```

## Parameters

All shake methods share the same basic values

* `intensity` float number for shake strength. Small hits use 0.2 to 0.5. Heavy impacts use 1.0 to 2.0.
* `duration` time in game ticks. 20 ticks equals 1 second.
* `frequency` wobble speed. Default is 1.0f. Lower is slow rumble, higher is fast buzz.

## Client Usage

Call this on client side, like on weapon firing or custom hits.

```java
import com.rijz.camerashakelib.CameraShake;
import com.rijz.camerashakelib.ShakeInstance;

// simple shake (intensity, duration in ticks)
CameraShake.shake(0.4f, 15);

// with custom frequency
CameraShake.shake(0.6f, 25, 1.5f);

// shake with frequency or endless rumble
ShakeInstance shake = new ShakeInstance(0.8f, 30, 1.2f);
ShakeInstance rumble = new ShakeInstance(0.5f, 40).noDecay();

CameraShake.shake(shake);

// check if camera is shaking
boolean active = CameraShake.isShaking();

// stop all shakes
CameraShake.stopAll();
```

## Server Usage

Call this on server side, like during explosions or boss attacks.

```java
import com.rijz.camerashakelib.CameraShake;

// one player
CameraShake.send(serverPlayer, 0.5f, 20);

// nearby players, gets weaker further away
CameraShake.sendNearby(serverLevel, explosionPos, 16.0, 1.2f, 30);

// everyone on server
CameraShake.sendAll(server, 0.8f, 60);

// stop shake for a player
CameraShake.stop(serverPlayer);

// check if player has the mod installed
if (CameraShake.isSupported(serverPlayer)) {
    // custom client logic if needed
}
```

Players without the mod still get a vanilla hurt tilt so they feel the hit.

## In Game Commands

Test shakes directly in game.

```
/camerashake <intensity> <duration> [frequency]
/camerashake <targets> <intensity> <duration> [frequency]
/camerashake stop [targets]
```

Examples

```
/camerashake 0.8 25
/camerashake PlayerName 1.0 30
/camerashake @a 1.2 40 2.0
/camerashake stop @a
```