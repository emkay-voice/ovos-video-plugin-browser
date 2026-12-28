# <img src='https://raw.githubusercontent.com/emkay-voice/ovos-video-plugin-browser/main/icon.png' card_color='#000000' width='50' height='50' style='vertical-align:bottom'/> ovos-video-plugin-browser

A video player for [ovos-media](https://github.com/OpenVoiceOS/ovos-media), OpenVoiceOS' media service: it shows videos **on the
screen, in a browser** – and the players of stations that only let themselves be seen on their own web page.

Made for [Emkay](https://github.com/emkay-voice/emkay), OpenVoiceOS in the browser, and works on any OpenVoiceOS whose screen is
[ovos-gui-web](https://github.com/emkay-voice/ovos-gui-web). The television skill,
[ovos-skill-tv](https://github.com/emkay-voice/ovos-skill-tv), is shown with it. Its sibling for sound is
[ovos-audio-plugin-browser](https://github.com/emkay-voice/ovos-audio-plugin-browser), where this player was until 0.4.0.

## Install

```bash
pip install ovos-video-plugin-browser
```

It needs ovos-media 4 or later. In Emkay it is there already. Elsewhere, turn it on in `~/.config/mycroft/mycroft.conf`, inside
`media` if it is there, and restart OpenVoiceOS:

```json
{
  "media": {
    "video_players": {"screen": {"module": "ovos-media-video-plugin-screen"}},
    "preferred_video_services": ["screen"]
  }
}
```

It has no settings of its own.

## Videos

The screen plays them, as mycroft-gui's media service does. The plugin sends mycroft-gui's `gui.player.media.service.play`
{track, mime}, pause, resume and stop, and puts up OCP's pages (Home, `OVOSVideoPlayer`, `PlaylistView`) with the
video's title. The screen answers with `…sync.status` {state} and `…current.media.status` {status}, which become
ovos-media's TRACK_START, PAUSED, RESUMED, END_OF_MEDIA and ERROR, and asks for the title with `…get.meta`.
ovos-gui-web plays them in a `<video>`; so does mycroft-gui's own media service. It is the MediaBackend v2 heir of
ovos-media-plugin-qt5's video player, which ovos-media 4 no longer loads.

## Videos that are web pages

Some stations only let others show them in their own player, which is a web page. For OCP that is still a video, with an
address that starts with `webplayer//`, and the screen shows it. A media provider or a skill gives OCP a video at

- `webplayer//https://…` – a page that is shown as it is. `{at}` in the address becomes the seconds seen so far, so it can go
  on after a pause.
- `webplayer//<anything else>`, such as `webplayer//tv/archive/space` – a page a skill knows. The screen asks on the bus each
  time it needs one, and the skill answers:

```
ovos.webplayer.page.get           {address, at}
ovos.webplayer.page.get.response  {html or url, skill_id, seconds}   a page. skill_id: whose it is, so taps on it go there.
                                                                     seconds: how long it lasts, then the screen asks again
                                  {elsewhere: true, skill_id}        the skill shows it on another screen: nothing here, but
                                                                     "pause" and "stop" are about it
                                  {ended: true}                      there is no more: OCP goes on with its next
                                  {error: "…"}                       it can't be shown
ovos.webplayer.ended              {address}                          from the skill: it is over before that
ovos.webplayer.changed            {address}                          from the skill: ask again, there is another page for it
ovos.webplayer.paused, .resumed, .closed   {address}                 to the skill
```

Answer with `message.response(…)`, since the screen looks for its own question in the context, and within five seconds.

"Pause", "resume", "next" and "stop" work as for any video. Nobody can hear from such a page what it does, so what the screen
asked for is what it tells OCP. It can't be turned down either: when somebody talks to the assistant it leaves the screen, and
comes back where it was; the skill's own words are heard over it. Another skill's page is waited for, and one that keeps the
screen, such as a game, stops the video.

On a device without this screen, OCP says that it can't play it.

## Limits

- **Formats** are whatever the browser plays. An `http://` video isn't shown on an https page.
- A web page has to allow being shown in another page, as stations' own players do.
- A video can't be wound from OpenVoiceOS; the screen's own controls can.

## Questions and ideas

Ask, share an idea or show what you made in [Plugins & Voices](https://github.com/orgs/emkay-voice/discussions/categories/plugins-voices) in Emkay's discussions – reading needs no account. Something that doesn't work goes in this repo's [issues](https://github.com/emkay-voice/ovos-video-plugin-browser/issues).

## License

Apache-2.0. Made by [emkay-voice](https://github.com/emkay-voice), maintained by Andreas Lorensen.
