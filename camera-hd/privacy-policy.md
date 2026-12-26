---
layout: default
title: Privacy Policy - Camera HD
permalink: /camera-hd/privacy-policy
---

# Privacy Policy

**Camera HD** (the "App")
Developer: H&D Apps ("we", "us")
Effective date: December 26, 2026
Contact: maithihue2@gmail.com

This Privacy Policy explains what information the App uses, who receives it, and the choices you have. Camera HD is a camera, document scanner, photo editor and video editor. We do not ask you to create an account, and we do not run any servers that receive your photos, videos, scans, recordings, or personal information. Your photos and videos are processed on your device. The App shows ads through Google AdMob, and it can download free music from a library hosted on our website; both are described below. We do not sell your data.

## 1. Information we collect ourselves

None. We do not collect your name, email address, contacts, photos, videos, scans, audio, location, or any other personal information on our side. We have no server that could receive it.

The photos, videos, scans and voice recordings you make, the projects you edit, and the App's settings (for example grid, timestamp, filter, and photo size) are stored **only on your device**. They are never sent to us.

## 2. Permissions and how they are used

- **Camera.** Requested when you open the App. It is used to show the viewfinder and to take photos and record videos.
- **Microphone.** Requested only when you start recording a video, or when you tap Record in the video editor to add a voice-over. It is used only to record sound into that video or voice-over on your device. If you decline, you can still record videos without sound and add audio from files. The App does not record audio in the background.
- **Location (optional, off by default).** Requested only after you turn on the "Location stamp" feature. See section 5.
- **Photos and videos you pick.** The App uses Android's Photo Picker and file chooser, so it only reads the photos, videos and audio files you select. It does not ask for permission to read all of your photos or storage.
- **Storage.** Android 10 and newer: the App needs no storage permission; it saves your photos, videos and scans to the shared gallery folder `DCIM/CameraHD` using Android's standard media storage. Android 9 and older: the App asks for permission to write files to your device storage so that it can save them.
- **Internet and network state.** Used for: the address lookup of the optional Location stamp (section 5), the components behind the optional Scan feature (section 6), showing ads (section 7), and the free music library (section 8). The App does not send your photos, videos, scans, recordings, or any other personal data to us.
- **Notifications (Android 13 and newer).** Used to show the progress and the result of a long video export while the App is in the background. It is asked when you start your first long export. If you decline, exporting still works and you just do not see the notification.
- **Foreground service and wake lock.** Used only while a video export is running, so that Android does not stop it when you switch to another app or the screen turns off. You can cancel the export at any time. It stops when the export ends.
- **Advertising ID.** Used by Google AdMob as described in section 7. You can reset or delete it in your Android settings.
- **Other permissions added by Google libraries** (for example ad services, wake lock) are used only to show and measure ads, run the scanner, and keep those libraries stable.

## 3. Photo and video editing

Cropping, text, drawing, beauty adjustments, filters, effects, music, voice-over and video export all run on your device. The App reads only the files you choose, never overwrites your originals, and saves the result as a new file in `DCIM/CameraHD`. Temporary working files are kept in the App's private storage and deleted when the export finishes, is cancelled, or fails, and on later launches. The Slim face and Big eyes tools use Google's **ML Kit Face Detection**, which runs inside Google Play services on your phone, to find the outline of faces in the photo you are editing. It does not identify who a person is (no face recognition), the face data is used only for that edit and is not stored, and your photo is not sent to Google or to us. ML Kit may send the same kind of technical metrics described in section 6. The App does not upload your media anywhere.

If you share a finished photo or video, you choose the app that receives it; what that app does is governed by its own policy, not ours.

## 4. Voice recordings

A voice recording is made only after you tap Record, and it is stored on your device (in the App's private storage) until you remove it, finish the project, or clear the App's data. It is never uploaded by the App.

## 5. Location stamp (optional)

Camera HD has an optional feature, "Location stamp", that prints the place where a photo was taken (an address, or GPS coordinates) onto the photo. The video editor can also print a date and a place name on a video: you type the place yourself, or you may choose to use your current location. **This feature is off by default.**

- The App asks for Location permission only after you turn this feature on, and it shows a short explanation first. If you tap "Not now" or dismiss the explanation, the feature stays off and no permission is requested.
- When the feature is on, the App reads your device location when you take a photo (or when you choose to use your current location), and only while the App is open on your screen. It does not track you and does not use location in the background. If a fresh location is not available quickly, the App may use a location your device obtained within the last two minutes. For a series of photos, the App may reuse the same location for up to about 30 seconds, kept in the device's memory only.
- **Address lookup.** To turn coordinates into a street address, the App asks your device's built-in address-lookup service (Android's Geocoder). This service is provided by your device and its location-service provider (on most phones, Google), not by us, and it may send the coordinates over the internet to its servers to find the address. How that provider handles the coordinates is governed by its own privacy policy (for Google: [policies.google.com/privacy](https://policies.google.com/privacy)). We do not receive these coordinates and we do not store them. If your device has no internet connection or no such service, the App prints the coordinates only.
- **What is saved.** The location is saved only as text drawn on the photo or video, which stays on your device. If you also turn on "Save location in photo details" (off by default), the coordinates are written into the photo file's metadata (EXIF) on your device. Anyone you share such a file with may be able to see the printed text and the metadata, so please check before sharing.
- **Precision.** If you allow only approximate location in your phone's settings, the App still works and prints a less precise place.
- The App does not write your coordinates to logs or keep a history of locations. We do not use this location for advertising.

## 6. Document scan (Scan tab, optional)

Camera HD has a "Scan" tab that scans one document page and saves it as an image. The tab appears only on phones that have Google Play services. You use it only if you tap it.

- **How it works.** The scan screen (camera view, edge detection, cropping, filters) is provided by Google's **ML Kit Document Scanner**, which runs inside Google Play services on your phone. The scanner module is downloaded by Google Play services, so the first use may need an internet connection.
- **Your scans stay on your device.** According to Google, the scan processing happens on your device, and ML Kit does not send your images or the results to Google's servers ([ML Kit terms](https://developers.google.com/ml-kit/terms)). We do not receive your scans. The App saves the result as a JPEG in `DCIM/CameraHD/Scans` on your device.
- **Technical metrics sent to Google.** ML Kit may send technical information about how the scanner works to Google, for example device model and OS version, the App's package name and version, an identifier for this installation, performance figures such as processing time, the kind of event, and error codes. It does not include the content of your scans. Google handles this data under [Google's Privacy Policy](https://policies.google.com/privacy). We do not receive it and cannot control it.

## 7. Advertising

The App contains ads, shown by **Google AdMob** (Google Mobile Ads SDK). Ads appear after you save an edit (a full-screen ad) and as a banner on the export-progress and saved screens. There are no ads in the camera, the scanner, or while you are editing.

- **What Google receives.** To show and measure ads, prevent fraud and analyze use, the Google Mobile Ads SDK collects and uses information such as your device's advertising ID, IP address (which gives an approximate location), device and app information, how you interact with ads and the App (for example app launches, taps and video views), and crash and performance diagnostics. This data is sent to Google over an encrypted connection and handled under [Google's Privacy Policy](https://policies.google.com/privacy) and [how Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). We do not receive this data about you. Google and its ad partners may use it to personalize ads where you allow it.
- **Your choices.** In the European Economic Area, the United Kingdom and Switzerland, the App shows Google's consent form (User Messaging Platform) before any ad is requested. You can review or change your choice at any time in **Settings > Privacy options** (shown where required by law). In some US states you may have the right to opt out of the sale or sharing of personal information; where this applies, the App offers the choice through Google's consent tools. On Android you can also reset or delete your advertising ID, or opt out of ads personalization, in your phone's settings (Settings > Google > Ads, or Settings > Privacy > Ads; the exact path depends on your phone).
- **No ads for children.** The App is not directed to children (see section 13), and ads are not requested with child-directed treatment.
- We do not control the ads' content, which is supplied by advertisers through Google. If an ad seems inappropriate, you can report it from the ad itself.

## 8. Free music library

The video editor and the photos-to-video feature include a music library of tracks that are free to use (CC0 / public domain). When you open the library, the App downloads a small list of tracks (a catalog file) from our website, `hd-app-2026.github.io`, which is hosted on **GitHub Pages**. When you preview a track the App streams it, and when you tap "Use" it downloads that track and keeps a copy in the App's private storage so you can use it again.

- **What is sent.** Like any web request, the request carries your device's IP address and basic technical details (for example the file requested and your device's network information). The App does not add any account, advertising ID, or other identifier of ours to these requests. The server that hosts the files (currently GitHub, Inc.) can see these details and handles them under its own privacy statement ([docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)). We do not receive or store these request details. If we later host a track on another public HTTPS server, that server will see the same kind of details.
- **Nothing else is uploaded.** The library only downloads files; it never sends your media or choices to us.
- **Your own music.** If you choose audio files from your phone, they are read on your device and are not uploaded. Please use only music and recordings you have the right to use.
- You can clear the downloaded tracks by clearing the App's storage in Android settings.

## 9. Sharing

The App has no sharing service of its own. When you tap Share, or open your last photo, video or scan, Android hands the file to the app you choose (a messaging app, your gallery, and so on); what that app does with it is handled by that app, not by us, and we do not receive it.

## 10. Your choices and rights

- **Ads.** See section 7. You can use the camera and scanner without ever seeing an ad; ads are tied to saving edits.
- **Location.** Turn "Location stamp" off in the App's Settings at any time, or remove the Location permission in your phone's system settings. When the feature is off, the App does not access your location.
- **Microphone, camera and notifications.** You can remove these permissions in your phone's system settings at any time.
- **Your photos, videos, scans and recordings.** They are yours and are on your device. You can delete them from your gallery at any time.
- **Your rights.** Depending on where you live, you may have the right to access, correct, delete, or port your personal data, to object to or restrict processing, to withdraw consent, and to lodge a complaint with your data protection authority. We hold no personal data about you, so there is nothing for us to retrieve or delete. For data held by Google or other providers described above (ads, the address-lookup provider, ML Kit metrics) or by the host of the music library, use their own tools or contact them.

## 11. Legal bases (EEA and UK)

Camera, microphone, location and notifications are accessed only with your permission, which you can withdraw at any time. Ad personalization and the use of the advertising ID depend on your consent given through the consent form where required.

## 12. Data retention and deletion

We keep no personal data on our side. Photos, videos, scans, recordings and settings on your device stay there until you delete them, uninstall the App, or clear its storage. Files saved in `DCIM/CameraHD` (including `DCIM/CameraHD/Scans`) may remain on your device after you uninstall the App until you delete them. Retention of data handled by Google (ads, ML Kit, address lookup) or by the music library host is governed by their own policies.

## 13. Children

Camera HD is **not directed to children**. We do not knowingly collect personal information from anyone, including children. The App is intended for people aged 16 and older. If you believe a child has used the App in a way that concerns you, contact us at maithihue2@gmail.com.

## 14. Security

Your photos, videos, scans, recordings and settings stay on your device and are protected by Android's security features. The App itself does not transmit them. Network requests made by the App (ads, music library, address lookup, scanner module) use encrypted connections (HTTPS).

## 15. International data transfers

We do not transfer your data. Google (ads, ML Kit, address lookup) and the music library host may process the data described in this policy in countries other than your own, under their own safeguards.

## 16. Changes to this policy

If we change this policy, we will post the new version on this page and update the effective date before the change reaches the App. Material changes will also be noted in the App's update notes.

## 17. Contact

H&D Apps
Email: maithihue2@gmail.com
