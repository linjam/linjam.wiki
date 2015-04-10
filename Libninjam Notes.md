#### Libninjam Notes

##### DONE:
refactor audioStreamer classes to be more OOP
  * added audioStreamer::WinApi, audioStreamer::MacApi, audioStreamer::NixApi public enums
  * added many audioStreamer::DEFAULT_* device default public constants
  * added NINJAM constants namespace in constants.h
  * added NINJAM::MAX_USER_NAME_LEN, NINJAM::MAX_CHANNEL_NAME_LEN,
          NINJAM::MAX_DEVICE_NAME_LEN, NINJAM::HOST_CHARS, NINJAM::NICK_CHARS constants
  * named the NJClient:: connection status enum (as NJClient::ConnectionStatus)
  * added NJClient::ConnectionStatus, NJClient::SubscribeMode, NJClient::SaveMultitrack,
          NJClient::SaveMixdown, NJClient::DebugLevel enums
  * added NJClient::GetLocalChannelName() convienence method
  * added create_audioStreamer_ALSA() override accepting explicit params
  * moved all create_audioStreamer_* functions into audioStreamer class
        and renamed as NewASIO, NewKS, NewDS, New,WAVE, NewCA, NewJACK, NewALSA
  * added audiostream_njasiodrv.cpp (functinality extraced from njasiodrv_if.cpp)
    * re-wrote njasiodrv_create_asio_streamer to accept explicit params
          (renamed as NewASIO())
    * re-wrote init_dll() and njasiodrv_avail()
          (renamed as LoadNjasiodrvDll() and IsNjasiodrvAvailable())
    * renamed pointer cas() to newASIO()
  * added audioStreamer::ASIO_DLL_FILENAME, audioStreamer::ASIO_CONSTRUCTOR_NAME,
          audioStreamer::ASIO_ARGS_FMT private constants
  * added DsDevice struct and audioStreamer::DsDevices vector
  * added audioStreamer::GetDsNames(),      audioStreamer::GetDsNamesCSV(),
          audioStreamer::GetDsGuids(),      audioStreamer::GetDsGuidsCSV(),
          audioStreamer::GetDsGuidByName(), audioStreamer::GetDsGuidIdx(),
          audioStreamer::DsGuidToString(),  audioStreamer::DsGuidFromString()
          audioStreamer::DsEnumDo() public helpers
  * added audioStreamer::LoadDsDevices(), audioStreamer::StoreDsDevice() private helpers
  * added audioStreamer::getNInputChannels(), audioStreamer::getNOutputChannels(),
          audioStreamer::getSampleRate(),     audioStreamer::getBitDepth()
          audioStreamer::GetASIODriverName() public getters
  * removed (commented out) unused function mixFloats(() in WDL/pcmfmtcvt.h
  * wrapped many LOC GCC pragmas to suppress warnings (MSVC will still complain)
  * wrapped LOC with pragmas to suppress -Wwrite-strings in:
      * WDL/string.h                         - returning literal from char *Get()
      * WDL/jnetlib/httpget.h                - call to getheader()
      * WDL/jnetlib/connection.cpp           - exclusively setting of JNL_Connection::m_errorstr
      * WDL/jnetlib/httpget                  - primarily calls to JNL_HTTPGet::seterrstr()
      * ninjam/njclient.cpp                  - primarily calls to NJClient::writeLog()
      * ninjam/audiostream_alsa.cpp          - in deprecated create_audioStreamer_ALSA()
      * ninjam/cursesclient/cursesclient.cpp - call to highlightoutline()
      * ninjam/server/ninjamsrv.cpp          - exclusively calls to logText()
      * ninjam/server/usercon                - primarily calls to logText() (in ninjamsrv.cpp)
                                                 mpb_server_auth_reply::errmsg
                                                 mpb_server_userinfo_change_notify::build_add_rec
    affected LOC =>
      WDL/string.h:178
      WDL/jnetlib/httpget.h:73
      WDL/jnetlib/connection.cpp:16:14
      WDL/jnetlib/connection.cpp:58:16
      WDL/jnetlib/connection.cpp:70:16
      WDL/jnetlib/connection.cpp:133:22
      WDL/jnetlib/connection.cpp:144:20
      WDL/jnetlib/connection.cpp:162:22
      WDL/jnetlib/connection.cpp:171:22
      WDL/jnetlib/httpget.cpp:146:28
      WDL/jnetlib/httpget.cpp:176:40
      WDL/jnetlib/httpget.cpp:225:51
      WDL/jnetlib/httpget.cpp:282:15
      WDL/jnetlib/httpget.cpp:365:20
      ninjam/njclient.cpp:465:21
      ninjam/njclient.cpp:821:29
      ninjam/njclient.cpp:822:31
      ninjam/njclient.cpp:1054:61
      ninjam/njclient.cpp:1581:73
      ninjam/njclient.cpp:1629:91
      ninjam/audiostream_alsa.cpp:412:15
      ninjam/audiostream_alsa.cpp:413:16
      WDL/lineparse.h:178:46
      ninjam/cursesclient/cursesclient.cpp:572:121
      ninjam/cursesclient/cursesclient.cpp:668:119
      ninjam/cursesclient/cursesclient.cpp:778:14
      ninjam/cursesclient/cursesclient.cpp:1014:24
      ninjam/server/usercon.cpp:135:106
      ninjam/server/usercon.cpp:186:68
      ninjam/server/usercon.cpp:188:17
      ninjam/server/usercon.cpp:299:77
      ninjam/server/usercon.cpp:302:17
      ninjam/server/usercon.cpp:310:61
      ninjam/server/usercon.cpp:374:60
      ninjam/server/usercon.cpp:413:57
      ninjam/server/usercon.cpp:416:19
      ninjam/server/usercon.cpp:439:113
      ninjam/server/usercon.cpp:439:113
      ninjam/server/usercon.cpp:439:113
      ninjam/server/usercon.cpp:446:58
      ninjam/server/usercon.cpp:499:31
      ninjam/server/usercon.cpp:554:65
      ninjam/server/usercon.cpp:650:29
      ninjam/server/usercon.cpp:951:117
      ninjam/server/usercon.cpp:1192:20
      ninjam/server/ninjamsrv.cpp:150:90
      ninjam/server/ninjamsrv.cpp:198:60
      ninjam/server/ninjamsrv.cpp:345:70
      ninjam/server/ninjamsrv.cpp:390:65
      ninjam/server/ninjamsrv.cpp:418:72
      ninjam/server/ninjamsrv.cpp:499:82
      ninjam/server/ninjamsrv.cpp:553:112
      ninjam/server/ninjamsrv.cpp:558:98
      ninjam/server/ninjamsrv.cpp:573:114
      ninjam/server/ninjamsrv.cpp:578:109
      ninjam/server/ninjamsrv.cpp:583:140
      ninjam/server/ninjamsrv.cpp:591:52
      ninjam/server/ninjamsrv.cpp:628:68
      ninjam/server/ninjamsrv.cpp:657:91
      ninjam/server/ninjamsrv.cpp:776:36
      ninjam/server/ninjamsrv.cpp:781:39
      ninjam/server/ninjamsrv.cpp:785:60
      ninjam/server/ninjamsrv.cpp:790:73
      ninjam/server/ninjamsrv.cpp:807:53
      ninjam/server/ninjamsrv.cpp:811:51
      ninjam/server/ninjamsrv.cpp:970:61
      ninjam/server/ninjamsrv.cpp:975:109
      ninjam/server/ninjamsrv.cpp:990:35
      ninjam/server/ninjamsrv.cpp:1004:34
  * wrapped LOC with pragmas to suppress -Wformat in:
    * ninjam/njclient.cpp - sprintf format string
    affected LOC =>
      ninjam/njclient.cpp:1574:132
  * wrapped LOC with pragmas to suppress -Wdeprecated-declarations in:
    * ninjam/audiostream_jack.cpp - call to deprecated JACK1 "constructor"
    affected LOC =>
      ninjam/audiostream_jack.cpp:163:19
      ninjam/audiostream_jack.cpp:163:45
  * wrapped LOC with pragmas to suppress -Wunused-result in:
    * cursesclient.cpp - return value of fgets
    * ninjamsrv.cpp    - return value of fgets
    affected LOC =>
      cursesclient.cpp:982:41
      cursesclient.cpp:1077:41
      cursesclient.cpp:1087:43
      cursesclient.cpp:1156:34
      ninjamsrv.cpp:530:30
      ninjamsrv.cpp:353:32


##### TODO:
* config_play_prebuffer enum ?
* should_save_ogg and should_save_wav undocumented - no instance vars config only
* config_debug_level , config_autosubscribe undocumented
* all members of audioStreamer class are public (not very OOP)
  * all audioStreamer "constructors" are not even class members (fixed - kinda)
        they are all now class methods of audioStreamer abstract superclass
  * audioStreamer subclass naming is confusing
    * e.g. audioStreamer_KS is not a audioStreamer but audioStreamer_KS_asiosim is
    * audioStreamer_KS_asiosim constructor take 2 audioStreamer_KS as args (in,out)
    * suggest move device instantiation from global "constructor" into real constructor
     * e.g. the body of audioStreamer::NewKS() into audioStreamer_KS_asiosim::audioStreamer_KS_asiosim()
    * suggest renaming all audioStreamer* classes to NjAudio*
      e.g. audioStreamer would become NjAudio
      e.g. audioStreamer_KS_asiosim would become NjAudioKS
    * suggest renaming all non-audioStreamer audioStreamer* classes to NjDevice*
      e.g. audioStreamer_KS would become NjDeviceKS
* most of the LinJam NJClient/audioStreamer helpers could be public methods of NJClient and audioStreamer
* latency estimation could be a public method of audioStreamer
      if n_buffers and buffer_size instance vars were added
* auto-agree could be a feature of NJClient by deferring mpb_client_auth_user reply to MESSAGE_SERVER_AUTH_CHALLENGE until the client is ready to accept (as of now the server will timeout if license is not accepted in 45 sec while LicenseAgreementCallback is blocking) - ideally also setting "mpb_server_auth_challenge::license_agreement_version" server-side and pre-setting "NJClient::accepted_license_versions" client-side to avoid calling LicenseAgreementCallback at all if match is found
* support for faux-stereo pairs and/or true stereo
* support for chord progression display
* support for elected soundman
* registered users - vote to kick - vote for soundman
* normalizing/conditioning features such as auto-gain and limiter
* make local channel "gain" knob actually set input gain instaed of monitor level
* are subscriptions IDs (nicks) per-server or universal - probably universal but that would be wonky
* currently the only way to distinguish a login failure due to room full
      is to compare Client->GetErrorStr() to "server full" on NJC_STATUS_CANTCONNECT
      - a new NJClient::ConnectionStatus state NJC_STATUS_ROOMFULL would be nifty
* create_audioStreamer_JACK issues warning "jack_client_new: deprecated"
* full JACK support/integration on all JACK supported OSes
* provide a few more device query helpers so we can avert C-style memory sharing
      especially getters for current n_buffers and buffer_size
        for KS "constructor" (modifies ks_n_buffers and ks_buffer_size params)
      and getter for current device name
        for CA "constructor" (modifies device_name buffer param)
  this could include full device enumerations as in LinJam ConfigAudio::query*Devices(
* most of libninjam does not explicitly respect any of the new constants in constants.h
      nor the enums in njclient.h
* locate the code that handles host and username validation to be certain how validation is handled
      e.g. njclient.h states that usernames are case insensitive
           but currently only these specifications exist (again not enforced)
      const std::string HOST_CHARS = "0123456789abcdefghijklmnopqrstuvwxyz-." ;
      const std::string NICK_CHARS = "0123456789abcdefghijklmnopqrstuvwxyz-_" ;
* locate the code that handles channelname validation for the same reason
      e.g. experiments have shown channelnames may be absurdly long (> 2000 chars)
* the file cliplogcvt.cpp (and VC project files) was excluded from libninjam
      probably because it was not in the cclient or osxclient tarballs
      but it does seem to have been written to be OS agnostic so perhaps may be useful
    perhaps as well other utilities such as jamfarm and njcast
      if the original authors are willing to GPL them
* added cliplogcvt project - compiles on nix and is partially functional but is buggy


#### Notes

### re: is_stereo - this essentially equates to is_pannable

### re: config_savelocalaudio

  * semantics =>
      (these semantics are expressed in v0.07 as enum SaveMultitrack)
    * win32ninjam stores this as separate keys in .ini as noted below
           options are not mutually exclusive but savelocalwav depends on savelocal
    * gNinjam stores this as a single int at gconf key '/savelocalaudio'
           options are mutually exclusive but SAVE_OGG_AND_WAV implies SAVE_OGG
```
    njclient.h in NJClient::NJClient()
      (SaveMultitrack -1) // makes it try to delete the remote .oggs as soon as possible
      (SaveMultitrack  0) // save none (default) - how does this differ from -1 above ??
      (SaveMultitrack  1) // to save compressed files
      (SaveMultitrack  2) // to save .wav files as well
    "save compressed files" probably means "keep downloaded ogg files"     ?
    "save .wav files" probably means "convert downloaded ogg files to wav" ?
    "makes it try" - does this "try" imply that it does not always succeed ?

    winclient.cpp in do_connect()
      (SaveMultitrack 1) win.ini('savelocal')    => ogg multitrack (unprocessed remotes)
      (SaveMultitrack 2) win.ini('savelocalwav') => wav multitrack?
      (win32 only      ) win.ini('saveogg')      => ogg mixdown
      (win32 only      ) win.ini('savewave')     => wav mixdown
```
  * algorithm =>
    * setup
      NOTE: bitrate is hard-coded to 24bit for both win32ninjam and gNinjam
```c
      // winclient.cpp in do_connect()
      g_client->config_savelocalaudio = 0
      if win.ini['savelocal']
        => g_client->config_savelocalaudio |= 1   (SaveMultitrack 1)
        if win.ini['savelocalwav']
          => g_client->config_savelocalaudio |= 2 (SaveMultitrack 2)
        => g_client->SetLogFile("clipsort.log")
      if win.ini['saveogg']
        =>                                        (no internal representation)
        => g_client->SetOggOutFile(fopen("output.ogg") , srate , n_chs , win.ini("saveoggbr"))
      if win.ini['savewave']
        =>                                        (no internal representation)
        => g_client->waveWrite = new WaveWriter("output.wav" , 24 , n_chs , srate)

      // gninjam.cc in main() - also repeated verbatim at:
      // window_preferences.cc in window_preferences::on_button_apply_clicked()
      switch (gconf('/savelocalaudio'))
        case SAVE_OGG_AND_WAV:                    (SaveMultitrack 2)
          => g_client->waveWrite = new WaveWriter("output.wav" , 24 , n_chs , srate)
          => (falls through to next case)
        case SAVE_OGG:                            (SaveMultitrack 1)
          => g_client->SetOggOutFile(fopen("output.ogg") , srate , n_chs , gconf("/ogg_bitrate"))
          => (falls through to next case)
        case SAVE_NONE:                           (SaveMultitrack 0)
          => g_client->config_savelocalaudio = savelocalaudio
          => break
        default: (case SAVE_TEMP)
          => g_client->config_savelocalaudio = -1 (SaveMultitrack -1)
      if (gconf('/save_log'))
        => g_client->SetLogFile(("clipsort.log")
```
    * cleanup
```c
    * winclient.cpp in do_disconnect()
    * gninjam.cc in main() (after main loop exits - but is actually commented out)
        for (n = 0; n < 16; n ++)
        {
          do unlink(filename); while (!WDL_DirScan.Next());
          RemoveDirectory(sessiondir/n);
        }
        RemoveDirectory(sessiondir);
```

### re: config_debug_level - handling of this seems a bit wonky
  * prints some data via printf and others via OutputDebugString()
  * never prints to log
  * semantics =>
```
    => config_debug_level > 0 => prints buffer underruns (windows only)
    => config_debug_level > 1 => traces normal network messaging
```


#### gNinjam Notes

for reference - these are some of the older pre-reqs for gninjam binary package
  * deb http://gehrignet.de/ubuntu/ jaunty/ # gninjam
  * deb http://gehrignet.de/ubuntu/ hardy/  # libninjam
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
