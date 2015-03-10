#### Introjucer Notes
* creating a LinearBarVertical reverts to LinearBar when jucer project is reloaded
* TextEditor properties has no option for parent becoming a TextEditor::Listener and generating an event handler as do other event generating components
* header guards are clobbered when file is viewed in Introjucer then saved


#### Juce Notes
* LinearBarVertical fill gradient is a vertical gradient (same orientation as the horizontal bar) which gives not the intended visual effect
* when ComboBox dropdown options are dismissed i see the following error in terminal
    ERROR: X returned BadMatch (invalid parameter attributes) for operation X_ConfigureWindow
  however there seems to be no ill effects of this
* documentation for Array::removeAllInstancesOf() is identical to Array::removeFirstMatchingValue() http://www.juce.com/api/classArray.html#a2023eddb4bd8a3e0df96ab789ef139ce
* post
```
unfocused juce app window intermittently steals focus away from other desktop apps (not yet determined which specific events cause this - if this occurs when the JUCE app is maximized it is brought to front of others - if this occurs when the JUCE app is not maximized it does not appear in front of others but nonetheless grabs keyboard focus - as a possibly related side note ive also noticed that when JUCE app is maximized it is in front of the LXDE taskbar and i must un-maximize it in order to see or access the taskbar
```
* post
```
  howto set color of ComboBox dropdown options , "text when none selected" , and "text when no items" - none of the 5 ComboBox::ColourIds have an effect on them (backgroundColourId , textColourId , outlineColourId , buttonColourId , arrowColourId) - the documentation ends abruptly with "To change the colours of the menu that pops up ..."
```
* post
```
i had this strange memory alignment issue that took me a while to solve and was solved with some advice i got in the juce channel on freenode and i was asked to post it here on this forum in case it may be useful to jules

when calling a public getter methods in a library - the return value was that of the a different private member - specifically the one declared just before it (ints)

ive verified that the correct getter was being called but it really was returning the value at one int previous

there is a standard app that uses the same library that is behaved correctly when calling the same getters so i knew the problem was not with the library

after exhausting my personal c debugging faculties i decided to ask for help in some irc channels - i found the juce channels on freenode and although i did not suspect this as a juce issue i asked in there anyways and a user "pi-" suggested that i scrutinize the makefile of the standard client for this lbrary to note any flags that conflict with or were absent in the juce makefile and i found the solution therein - of all the channels i asked in i must give props to "pi-" because no one else suggested looking at the compiler flags

the makefile for the original client app had a check for 64bit like:

ifeq ($(MACH), x86_64)
OPTFLAGS += -fPIC
else
OPTFLAGS += -malign-double
endif

the word "align" there looked suspicious so i added -malign-double to the juce makefile and the external library then behaved correctly
```


// scrollbar snippets
```
ScrollBar scrollbar ;
```
```
void scrollBarMoved(ScrollBar* scrollBarThatHasMoved , double newRangeStart) override ;
```
```
addAndMakeVisible (this->scrollbar = new ScrollBar) ;
this->scrollbar.setRangeLimits (visibleRange) ;
this->scrollbar.setAutoHide(false) ;
this->scrollbar.addListener(this) ;
```
```
this->scrollbar.setBounds(getLocalBounds().removeFromBottom(14).reduced(2)) ;
```
```
void scrollBarMoved(ScrollBar* scrollBarThatHasMoved , double newRangeStart) override ;
```
```
void MixerComponent::scrollBarMoved(ScrollBar* scrollBarThatHasMoved , double newRangeStart)
{
  if (scrollBarThatHasMoved == &scrollbar)
    setRange (visibleRange.movedToStartAt (newRangeStart));
}
```
