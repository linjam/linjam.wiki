#### Libninjam Notes  
* re: is_stereo - this essentially equates to is_pannable
* re: config_savelocalaudio
```
  * semantics =>
    win.ini("saveogg")      == ogg mixdown  
    win.ini("savewave")     == wav mixdown  
    win.ini("savelocal")    == ogg? multitrack  
    win.ini("savelocalwav") == wav multitrack
```
```
  * algorhythm =>
    config_savelocalaudio = 0
    if win.ini("savelocal")
      => config_savelocalaudio |= 1
      => if win.ini "savelocalwav"
        => config_savelocalaudio |= 2
    if win.ini("savewave")
      => config_savelocalaudio (no internal representation)
      waveWrite = new WaveWriter(GetWorkDir() + "output.wav" , 24 , ... )
    if win.ini("saveogg")
      => config_savelocalaudio (no internal representation)
      SetOggOutFile(fopen(GetWorkDir() + "output.ogg" ,"ab") , ... , win.ini("saveoggbr"))
    if config_savelocalaudio
      SetLogFile(GetWorkDir() + "clipsort.log")
```
* re: config_debug_level - handling of this seems a bit wonky
  * prints some data via printf and others via OutputDebugString()
  * never prints to log
```
  * semantics =>
    => config_debug_level > 0 => prints buffer underruns (windows only)
    => config_debug_level > 1 => traces normal network messaging
```


##### DONE:  
* added audioStreamer::Interface enum and audioStreamer::DEFAULT_* constants
* added NJClient::MAX_USERNAME_LEN , MAX_CHANNELNAME_LEN constants
* added NJClient::ConnectionStatus , SubscribeMode , SaveMultitrack , SaveMixdown , DebugLevel enums
* named the NJClient:: connection status enum
* added NJClient::GetLocalChannelName() convienence method
* overridden create_audioStreamer_ALSA() to accept explicit params


##### TODO:
* config_play_prebuffer enum ?
* should_save_ogg and should_save_wav undocumented - no instance vars config only
* config_debug_level , config_autosubscribe undocumented
* all members of audioStreamer class are public (not very OOP)
* all audioStreamer "constructors" are not even class members
* most of the LinJam NJClient helpers could be NJClient public methods
* auto-agree could be a feature of NJClient by deferring mpb_client_auth_user reply to MESSAGE_SERVER_AUTH_CHALLENGE until the client is ready to accept (as of now the server will timeout if license is not accepted in 45 sec while LicenseAgreementCallback is blocking) - ideally also setting "mpb_server_auth_challenge::license_agreement_version" server-side and pre-setting "NJClient::accepted_license_versions" client-side to avoid calling LicenseAgreementCallback at all if match is found
* support for faux-stereo pairs
* support for chord progression display
* support for elected soundman
* registered users - vote to kick - vote for soundman
* normalizing/conditioning features such as auto-gain and limiter
* make local channel "gain" knob actually set input gain instaed of monitor level
* create_audioStreamer_JACK issues warning "jack_client_new: deprecated"
* are subscriptions IDs (nicks) per-server or universal - probably universal but that would be goofy
* currently the only way to distinguish a login failure due to room full
      is to compare Client->GetErrorStr() to "server full" on NJC_STATUS_CANTCONNECT
      - a new NJClient::ConnectionStatus state NJC_STATUS_ROOMFULL would be nifty


#### gNinjam Notes  
for reference - these are some of the older pre-reqs for gninjam binary package
  * deb http://gehrignet.de/ubuntu/ jaunty/ # gninjam
  * deb http://gehrignet.de/ubuntu/ hardy/ # libninjam
```
  $ sudo apt-get install gninjam # with only jaunty repo
  The following packages have unmet dependencies:
   gninjam : Depends: libninjam-client (>= 0.02-7ubuntu2) but it is not installable

  $ sudo apt-get install gninjam # with both repos
  The following packages will be REMOVED:
    jackd2 jackd2-firewire libjack-jackd2-0 libjack-jackd2-dev
  The following NEW packages will be installed:
    gninjam jackd1 jackd1-firewire libgconf2-4 libgconfmm-2.6-1c2 libjack0
    libninjam-client libninjam-common libxcb-render-util0 libzita-alsa-pcmi0
    libzita-resampler1

  $ sudo apt-get build-dep gninjam
  The following packages will be REMOVED:
    jackd2 jackd2-firewire libjack-jackd2-0 libjack-jackd2-dev
  The following NEW packages will be installed:
    gir1.2-gtk-2.0 jackd1 libatk1.0-dev libatkmm-1.6-dev
    libcairo-script-interpreter2 libcairo2-dev libcairomm-1.0-dev libgconf2-dev
    libgconfmm-2.6-1c2 libgconfmm-2.6-dev libgdk-pixbuf2.0-dev libglibmm-2.4-dev
    libgtk2.0-dev libgtkmm-2.4-dev libharfbuzz-dev libharfbuzz-gobject0 libjack0
    libninjam-client libninjam-client-dev libninjam-common libninjam-common-dev
    libpango1.0-dev libpangomm-1.4-dev libsigc++-2.0-dev libxcb-shm0-dev
    libxcomposite-dev libxi-dev libxrandr-dev libzita-alsa-pcmi0
    libzita-resampler1 x11proto-composite-dev

  # NOTE: do not install - jackd1 libjack0 libninjam-client libninjam-client-dev libninjam-common libninjam-common-dev
  $ sudo apt-get install gir1.2-gtk-2.0 libatk1.0-dev libatkmm-1.6-dev libcairo-script-interpreter2 libcairo2-dev libcairomm-1.0-dev libgconf2-dev libgconfmm-2.6-1c2 libgconfmm-2.6-dev libgdk-pixbuf2.0-dev libglibmm-2.4-dev libgtk2.0-dev libgtkmm-2.4-dev libharfbuzz-dev libharfbuzz-gobject0 libpango1.0-dev libpangomm-1.4-dev libsigc++-2.0-dev libxcb-shm0-dev libxcomposite-dev libxi-dev libxrandr-dev libzita-alsa-pcmi0 libzita-resampler1 x11proto-composite-dev
The following NEW packages will be installed:
  gir1.2-gtk-2.0 libatk1.0-dev libatkmm-1.6-dev libcairo-script-interpreter2
  libcairo2-dev libcairomm-1.0-dev libgconf2-dev libgconf2-doc
  libgconfmm-2.6-1c2 libgconfmm-2.6-dev libgdk-pixbuf2.0-dev libglibmm-2.4-dev
  libgtk2.0-dev libgtkmm-2.4-dev libharfbuzz-dev libharfbuzz-gobject0
  libpango1.0-dev libpangomm-1.4-dev libsigc++-2.0-dev libxcb-shm0-dev
  libxcomposite-dev libxi-dev libxrandr-dev libzita-alsa-pcmi0
  libzita-resampler1 x11proto-composite-dev
```
