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

##### TODO:
* config_play_prebuffer enum ?
* should_save_ogg and should_save_wav undocumented - no instance vars config only
* config_debug_level , config_autosubscribe undocumented
* all members of audioStreamer class are public (not very OOP)  
* most of the LinJam NJClient helpers could be NJClient public methods
* auto-agree could be a feature of NJClient by deferring mpb_client_auth_user reply to MESSAGE_SERVER_AUTH_CHALLENGE
until the client is ready to accept (as of now the server will timeout if license is not accepted in 45 sec while LicenseAgreementCallback is blocking) - ideally also setting "mpb_server_auth_challenge::license_agreement_version" server-side and pre-setting "NJClient::accepted_license_versions" client-side to avoid calling LicenseAgreementCallback at all if match is found
* support for faux-stereo pairs
* support for chord progression display
* support for elected soundman
* registered users - vote to kick - vote for soundman
* create_audioStreamer_ALSA override allowing passing config params proper
