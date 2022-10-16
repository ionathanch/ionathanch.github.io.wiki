## General
- Enable/disable display manager: `sudo systemctl enable/disable {lightdm, sddm, gdm, ...}`
- Sessions: `/usr/share/xsessions/*.desktop`
- Greeters: `/usr/share/xgreeters/*.desktop`

## LightDM
### Changing the greeter
1. Install and configure greeter:
  - Slick greeter (`lightdm-slick-greeter`): `lightdm-settings` to configure
  - GTK+ greeter (`lightdm-gtk-greeter`): `lightdm-gtk-greeter-settings` to configure
2. Set up default greeter in `/etc/lightdm/lightdm.conf`:
   ```ini
   [Seat:*]
   ...
   greeter-session={slick-greeter, lightdm-gtk-greeter, ...}
   ```
   For more options, see [here](https://github.com/canonical/lightdm/blob/master/data/lightdm.conf).
3. Reload with `sudo systemctl restart lightm` and test with `dm-tool switch-to-greeter`.
