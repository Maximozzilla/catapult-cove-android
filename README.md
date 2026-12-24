# NoPop Catapult Cove (Android)

A slingshot physics demolition game for Android: pull back, aim, and launch
your crew of round critters into the Snortle forts. Tap mid-flight to trigger
each character's ability, topple destructible wood, glass, stone and metal
structures, and clear 40 levels with a boss fort every 10th level. Works
fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Catapult Cove is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise. New games and apps
are added daily.

## Features

- **Slingshot drag launch**: pull back from the slingshot, follow the dotted
  trajectory and power meter, release to fire. The camera follows your shot;
  drag the background to look around and pinch to zoom.
- **5 characters, tap abilities**: Pip dashes, Mira splits into three,
  Boomer explodes, Juno slams down, Ember bursts into fire.
- **Real destruction physics**: rotating, toppling structures with cracking
  wood, glass, stone and metal, powder kegs, chain explosions, particles and
  screen shake. Aim for legs, kegs and weak glass.
- **40 levels, 4 zones**: Dawn Cove, Ember Cliffs, Iron Reef and Storm Bay,
  with wind in later zones and a boss fort every 10th level.
- **Score, stars, coins and upgrades**: demolition scoring, unused-shot
  bonuses, and three upgrade tracks (impact damage, blast size, launch
  power). Progress saved on-device.
- **Corner HUD**, sounds and haptics with a mute toggle — no popups in the
  middle of the screen during play.

## How to play

1. Drag back from the slingshot to aim — the dots show your arc.
2. Release to launch, then tap mid-flight for the character's ability.
3. Defeat every Snortle before you run out of crew.
4. More destruction and fewer shots earn ★★★ and more coins.

## Install

[⬇ Download CatapultCove-v2.0.apk](https://github.com/minhasar/catapult-cove-android/releases/download/v2.0/CatapultCove-v2.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/CatapultCove-v2.0.apk`.
