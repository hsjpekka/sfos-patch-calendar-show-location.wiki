# Manual

Tapping event location on the event view page runs Qt.openUrlExternally() that starts a program depending on the [mime](https://specifications.freedesktop.org/mime-apps-spec/mime-apps-spec-latest.html)-settings. The list of possible choises becomes visible by press-and-hold, and can be modified in the patch settings.

<img src="https://coderus.openrepos.net/media/screenshots/calendar-show-location-calendar-show-location-screenshot.png" width="200" height="235"/>

To control what programs different x-schemes open, see [here](https://superuser.com/questions/162092/how-can-i-register-a-custom-protocol-with-xdg) or below.

To make JollaOpas start when `Qt.openUrlExternally("bus:search?to=address")` is executed, create file _open-bus.desktop_ in _$HOME/.local/share/applications_:
<p>
[Desktop Entry] <br>
Type=Application <br>
Name=bus scheme handler <br>
Exec=harbour-jollaopas -q %u <br>
MimeType=x-scheme-handler/bus; <br>
NoDisplay=true <br>
</p>

And run `xdg-mime default open-bus.desktop x-scheme-handler/bus`.