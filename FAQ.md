# FAQ

**Does Ember work outside COSMIC?**
The app may run on other Wayland desktops, but the panel applets, desktop widget and several
Quick panel controls are built for COSMIC. It's only tested on Pop!_OS 24.04 with COSMIC.

**Can I install just one applet?**
Yes. Every applet is its own package: `ember install clock`.

**Does Ember replace COSMIC's System Monitor?**
It doesn't remove anything. Both can be installed at once.

**Does it send data anywhere?**
No. Ember reads your system locally and stores settings and history in your home folder. The
only network use is the installer and `ember update` downloading releases from GitHub.

**Why a comic style?**
Each reading gets a machine that shows its state at a glance: flames rise with CPU load, a tank
fills with memory, a tower pulses with traffic.

**Is there an AppImage or Flatpak?**
Not yet; Ember ships as `.deb` packages. Its controls need direct access to the system, which a
Flatpak sandbox would limit.

**How do I report a bug?**
[Open an issue](https://github.com/n1th1n-19/ember/issues/new?template=bug.md) with your Ember
version (`ember version`) and a screenshot if it's visual. Security problems go to the
[private advisory form](https://github.com/n1th1n-19/ember/security/advisories/new).
