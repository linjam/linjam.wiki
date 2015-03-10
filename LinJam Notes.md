#### LinJam Notes  

##### DONE:
* #52 implement global app config
  * #54 design client config GUI feature
  * #56 design audio config GUI feature
  * #57 design subscriptions config GUI feature
    * GUI has three tabs - one each for client , audio , subscriptions nodes
    * added ConfigClient , ConfigNinjam , ConfigAudio , ConfigSubscriptions GUIs
    * added add and config btns to Channel for semantics (mutex overlapping w/ expand btn)
    * renamed ChannelConfig to ConfigChannel
    * removed remaining LinJamConfig Value holders (issue #33) except isAgreed (issue #14)
    * removed LinJamConfig::getNode() , getLeaf() methods
    * removed LinJamConfig::getClient() , getAudio() , getServer() methods  
  * #58 implement subscriptions config feature
    * implemented the intrinsic subscriptions/ignore feature
    * added LinJam::ConfigureSubscriptions() method
    * added LinJam::UpdateRemoteUserState() method
    * added NJClient::MAX_USERNAME_LEN , MAX_CHANNELNAME_LEN constants
    * added NJClient::ConnectionStatus , SubscribeMode , SaveMultitrack , SaveMixdown enums
    * added NJClient::GetLocalChannelName() convienence method
    * added Subscriptions and Subscription GUI classes
    * implemented LinJamConfig::valueTreeChildAdded() , valueTreeChildRemoved() methods
    * removed Channel::renameChannel() method
  * #55 implement client config feature
    * added NJClient::DebugLevel enum
    * added many audio config constants
    * added CONFIG::MIXDOWN_MODE_* xml params and constants  
  * #12 implement audio config feature
    * #12 hook up audio config GUI to storage
      * added juce audio modules
      * added juce audio device types constants
      * added CONFIG::MAC_DEVICE_ID , ALSA_CONFIG_ID xml params and constants
      * added CONFIG::DEFAULT_MAC_DEVICE  , DEFAULT_ALSA_CONFIG constants  
    * #12 hook Config GUI to trigger on LinJam::IsAudioEnabled value holder
      * added LinJam::HandleTimer() method
      * removed LinJam::HandleChatCommand() method
      * removed LinJam::IsInitialized class var
      * changed LinJam::IsAudioEnabled to value holder for Config GUI
      * added LinJam::ConfigDismissed() method
      * added NJC_STATUS_AUDIOERROR to NJClient::ConnectionStatus enum
      * removed LinJamApplication::getContainerComponent() , getChildComponent() methods
      * renamed ConfigClient class to Config
      * renamed ConfigNinjam class to ConfigClient
      * removed GUI::UNKNOWN_STATUS_TEXT
      * moved configButton from MasterChannels to MainContent
      * added GUI::CONFIG_BTN_X , CONFIG_BTN_Y constants
      * renamed GUI::CONFIG_BTN_XC , CONFIG_BTN_YC constants to GUI::HOVER_BTN_XC , HOVER_BTN_YC
      * removed juce audio modules  
      * removed juce audio device types constants  
      * removed ConfigAudio::queryDevices()
      * added ConfigAudio::queryDirectsoundDevices() , queryCoreaudioDevices() methods  

##### CURRENT:
* #52 implement global app config
  * #12 implement audio config feature
    * removed LinJamApplication::startTimers()
    * added LinJam::LinJamStatus enum (extension to NJClient::ConnectionStatus)
    * removed NJC_STATUS_AUDIOERROR from NJClient::ConnectionStatus enum
    * added LinJam::ConfigPending() method
    * changed LinJam::Status to value holder
    * added LinJam::UpdateStatus() method
    * LinJam::HandleStatusChanged() now fires async via LinJam::Status to value holder
    * added ConfigAudio::enableComponents() method
    * added JACK_SERVER config xml param and constant

##### TODO:
* Mixer , Channel , Channels , MainComponent unnecessarily? call resized() directly instead of just resizing

##### BUGS:
* remote channel controls get confused when idx's change (issue #31) ? maybe fixed (981de25)
* demeter stuff
  * Login should be passed in <server> store
  * License should be passed in <server> store
* re: unicode assertion failures  
  Phil_D - unicode in chat - JUCE Assertion failure in juce_TextEditor.cpp:535  
  Bilos - channel name string assertion failure ``` Strat.ø¤º°*°º¤ø, ```  
  also if unicode is present in the room topic gNinjam will crash on join
  rails also does not like this encoding
```
Completed 500 Internal Server Error in 2697ms
UPDATE "servers" SET "topic" = '''Am Dm7 Am G#�Am  G  F  Dsus4   Esus4 (oYo) ''', "bpm" = 92, $
ActiveRecord::StatementInvalid (PG::Error: ERROR:  invalid byte sequence for encoding "UTF8": $
```
  some experiments below -  only A & B interpret correctly but with assertion failures
```
char* unicode_c_str = Client->GetUserChannelState(user_idx , channel_idx) ;
DBG("A=" + String(                 unicode_c_str)) ;
DBG("B=" + String(                 unicode_c_str).toUTF8()) ;
DBG("C=" + String::fromUTF8(       unicode_c_str)) ;
DBG("D=" + CharPointer_UTF8(       unicode_c_str)) ;
DBG("E=" + String(CharPointer_UTF8(unicode_c_str))) ;
DBG("F=" + String(CharPointer_UTF8(unicode_c_str)).toUTF8()) ;
/*
DBG("G=" + CharPointer_UTF16(      unicode_c_str)) ;
DBG("H=" + CharPointer_UTF32(      unicode_c_str)) ;
*/
DBG("byteOrderMark8="      +
    String(CharPointer_UTF8:: isByteOrderMark(            unicode_c_str))) ;
DBG("byteOrderMark2="      +
    String(CharPointer_UTF8:: isByteOrderMark(            unicode_c_str).toRawUTF8())) ;
DBG("byteOrderMark16BE="   +
    String(CharPointer_UTF16::isByteOrderMarkBigEndian(   unicode_c_str))) ;
DBG("byteOrderMark16LE="   +
    String(CharPointer_UTF16::isByteOrderMarkLittleEndian(unicode_c_str))) ;
DBG("byteOrderMark8Valid=" +
    String(CharPointer_UTF8:: isValidString(              unicode_c_str , 1024))) ;
/*
DBG("byteOrderMark16V="    +
    String(CharPointer_UTF16::isValidString(              unicode_c_str , 1024))) ;
DBG("byteOrderMark32V="    +
    String(CharPointer_UTF32::isValidString(              unicode_c_str , 1024))) ;
*/
```


##### NOTES:  
* re: is_stereo - per NJClient this essentially equates to is_pannable  
  the semantics of this flag for LinJam is that this indicates its faux-stereo status  
  the actual client configuration is always stereo (pannable)  
  for faux-stereo pairs the stored value of pan is overridden to control both  
  * (pan <  0.0) => pairA = -1.0                , pairB = +1.0 + (pan * 2.0)
  * (pan == 0.0) => pairA = -1.0                , pairB = +1.0
  * (pan >  0.0) => pairA = -1.0  + (pan * 2.0) , pairB = +1.0  
  TODO: for remote channels the semantics of sink_n may need to be similarly overridden
    * (gNinjam seems to only allow panning if sink_n == 0)
