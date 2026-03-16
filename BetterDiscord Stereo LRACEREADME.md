# BetterDiscord Stereo LR
Last Update : 03.13.2026

## Changelog
**{ * } Crashing has been fixed :**
```
Crashing has been fixed by replacing ffmpeg and amending plugin issues thanks to ascend.
See previous read-me versions to view plugin updates.
```

**IMPORTANT NOTE**
This does fix crashing occurred by cameras starting and screenshares, however most mp4(s) and mp3(s) will not work, we are looking for a permanent fix to all issues please join the Discord to receive the latest updates.
Feedback is more than welcome, please star the repository too!

Once again, thanks to ascend for fixing this issue and helping with the majority of this!
https://discord.gg/62aNbWBJda

/**
 * @name StereoSound
 * @version 0.0.2
 * @author aceuslanmaz
 * @authorId https://github.com/ACEUSLANMAZ
 * @source https://github.com/ACEUSLANMAZ
 * @updateUrl https://github.com/ACEUSLANMAZ
 * @description Enables Stereo to your own microphone's output.
 */
module.exports = class StereoSound {
    constructor() {
        this.config = {
            info: {
                name: "StereoSound",
                authors: [{ name: "aceuslanmaz" }],
                version: "0.0.6",
            },
            defaultConfig: []
        };
        this.CheckPatch = new WeakSet();
    }
    start() {
        this.settingsWarning();

        const voiceModule = BdApi.Webpack.getModule(m => m?.prototype?.setRemoteVideoSinkWants);
        if (!voiceModule) return;

        BdApi.Patcher.after("StereoSound", voiceModule.prototype, "setRemoteVideoSinkWants", (thisObj, _args, ret) => {
            if (thisObj?.conn && !this.CheckPatch.has(thisObj.conn)) {
                this.CheckPatch.add(thisObj.conn);

                BdApi.Patcher.before("StereoSound", thisObj.conn, "setTransportOptions", (_thisObj, args) => {
                    const options = args[0];
                    if (!options) return;

                    if (options.audioEncoder) {
                        options.audioEncoder.channels = 2;
                    }
                    if (options.fec !== undefined) {
                    options.fec = false;
                    }
                    if (options.encodingVoiceBitRate < 512000) {
                    options.encodingVoiceBitRate = 512000;
                    }
                });
            }
            return ret;
        });
    }

    settingsWarning() {
        const voiceSettingsStore = BdApi.Webpack.getModule(m => typeof m?.getEchoCancellation === "function");
        if (!voiceSettingsStore) return;

        if (
            voiceSettingsStore.getNoiseSuppression() ||
            voiceSettingsStore.getNoiseCancellation() ||
            voiceSettingsStore.getEchoCancellation()
        ) {
            setTimeout(() => {
                BdApi.UI.showToast(
                    "⚠️ Please disable echo cancellation, noise reduction, and noise suppression for StereoSound",
                    { type: "warning", timeout: 5000 }
                );
            }, 1000);
        }
    }
    stop() {
        BdApi.Patcher.unpatchAll("StereoSound");
        this.CheckPatch = new WeakSet();
    }
};
