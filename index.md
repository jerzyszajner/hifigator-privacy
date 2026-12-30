---
layout: default
title: HiFiGator privacy policy
---

# HiFiGator privacy policy

Effective: 30 December 2026. This policy covers the HiFiGator app for Mac, iPhone and iPad, including its TestFlight versions.

HiFiGator is an internet radio player. It has no accounts, no ads, no analytics and no tracking, and its developer runs no server that the app talks to. To find and play stations, the app connects to services run by others. This page says which ones and what they receive.

## What stays on your device

Your saved stations and folders, the last station, the volume and the window settings are stored on your device. If you type an address with a password or a token in it and save it, the whole address is stored.

On an iPhone or iPad, the app also keeps what the Lock Screen needs for a speaker: the names, addresses and logos of the station that plays and the ones next to it, and the address of the speaker. This stays on the device and is replaced the next time a speaker plays.

On a Mac, the app checks whether a microphone is in use, so it can silence the radio during a call on headphones. It does not listen to the microphone or record anything.

## iCloud

If iCloud is on for HiFiGator, Apple's iCloud syncs your saved stations and folders between your own devices. This includes the whole address of each station. The developer cannot see this data. You can turn iCloud off for HiFiGator in the system settings of each device.

## Services the app connects to

Every internet connection shows your IP address to the server at the other end. The app adds no identifier for you or your device.

- **Radio Browser** (radio-browser.info), the public station directory. It receives the text you search for or the kind of music you choose, and the id, the tags, the country or the name of a station when you ask for similar ones. When you save an address you typed, or choose Find Details for a saved station, the app sends the address to ask for the station's name, logo and details. Only an address that looks public is sent, never one with a login or a query in it. When you play a station from the directory, the app reports that station's id, because the directory uses it to rank popular stations. Requests carry the app's name and version.
- **Radio stations.** To play a station, the app connects to that station's server. Before it shows search results or similar stations, it also connects briefly to the servers of the stations listed, to check that they can play. It does the same with an address you enter. On an iPhone or iPad with iOS or iPadOS 27 or later, while a speaker plays one of your saved stations, it also checks the saved stations next to it, up to ten before and ten after it in the list, so that you can change the station from the Lock Screen. A server may see technical details that the system's media player sends, such as the type of device and the system version.
- **Logo servers.** Station logos are loaded from the addresses given in the directory. These requests carry the app's name and version.
- **Spotify.** Only when you choose "Search in Spotify", the artist and the title of the song are passed to the Spotify app or website.

Many radio stations offer only unencrypted connections (HTTP). Someone on the same network can then see which station you play. Connections to Radio Browser are always encrypted.

These services handle data under their own rules. The developer of HiFiGator does not control them and receives nothing from them about you.

## Your local network

The app looks for speakers on your network: on a Mac while it runs, on an iPhone or iPad when you open Connect, and once a speaker was found there also when you open the app. It asks the devices it finds for their description, and sends the speaker you choose the station's address, name and playback commands. The speaker then connects to the station itself, or gets the sound from your Mac. Apart from speakers, the app connects to an address of your own network only if you enter one.

## TestFlight

If you test HiFiGator through Apple's TestFlight, Apple gives the developer your crash reports, usage details such as installs and sessions, your device model and system version, and any feedback and screenshots you send. If you were invited by email, the developer also sees your name and email address. This is used only to run the test and fix the app. Apple describes this in the TestFlight terms and its own privacy policy.

## Keeping and deleting data

- Delete a station in the app to remove it from your device and, with sync on, from iCloud.
- Delete the app to remove what it stored on that device. Data in iCloud is managed in your iCloud settings.
- Leave the test in the TestFlight app at any time. Ask the developer to delete your feedback or your invitation, or to tell you what they hold about you.
- For data held by Radio Browser, a station or Spotify, contact that service.

## Children

HiFiGator is not aimed at children, and the developer does not knowingly collect data about them.

## Changes and contact

If the app starts to handle data in another way, this page changes first, with a new date.

HiFiGator is made by Jerzy Szajner, a private person and not a company. Questions and requests: <hifigator.app@gmail.com>.
