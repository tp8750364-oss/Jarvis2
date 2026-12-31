# JARVIS, stage 1 (Windows 11)

## Architecture
Android app (stage 2) → encrypted link with device pairing → Windows agent
Windows agent: wake word + speech (Vosk, offline) → cognitive engine (`brain.py`) → task actions → voice (Piper, British male) and HUD (`ui.html`)

## Install
1. Install Python 3.12 from python.org and tick "Add to PATH".
2. In this folder run:
       pip install -r requirements.txt
       python -m piper.download_voices en_GB-alan-medium
       python jarvis.py
The first run downloads the speech models (internet needed once).

## Use
Say "wake up Jarvis" or «مشکی», or click the core. You can also just type and press Enter.
Examples: «کروم رو باز کن», "open SkyDrive", «یادداشت کن فردا ساعت ۹ جلسه», "lock my laptop".
Click the small orb to close the note panel.

## Status
Tested: command understanding (`brain.py`) on sample sentences.
Written but NOT tested on a real PC: window, animation, microphone, voice, Windows actions.

Not built yet: Android app, remote control, Wake-on-LAN, search summaries, window management, file search, running in the background, system info on screen, waveform.

## Limits
- The rule-based engine knows set phrasings, not every sentence.
- Small offline Persian recognition makes mistakes, especially with English app names.
- Power-on needs Wake-on-LAN support in the laptop's BIOS and network card, usually only from sleep or with mains power, and an always-on device at home to use it from outside.
- Android restricts Wi-Fi toggling and background microphone use.
- Windows sign-in is never bypassed; no password is stored.
