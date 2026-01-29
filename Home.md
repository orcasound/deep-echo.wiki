Welcome to the deep-echo wiki!

## Basic install plan

Val's emailed installation instructions:

```
To run this program you will need Python and need to install a couple of libraries.
Download the code to a folder.
In a terminal cd to that folder and then install two libraries.
pip install pygame
pip install numpy
then run:
python deep_echo_1.py
```

## Installation on OSX

On OSX, I had got an error when attempting `pip install pygame` so followed guidance [for compiling pygame on a Mac](https://www.pygame.org/wiki/MacCompile). Specifically, I ran these lines:

```
brew install sdl2 sdl2_image sdl2_mixer sdl2_ttf pkg-config
brew install Caskroom/cask/xquartz
brew install portmidi
python3 -m pip install git+https://github.com/pygame/pygame.git
```

But that last line failed -- basically because **pygame** isn't quite ready for my version of Python (no pre-built wheels for 3.13.1 on OSX)... So, (with help from ChatGPT) I reverted to using Python 3.12.8 via:

```
asdf install python 3.12.8
asdf local python 3.12.8
pip install pygame
```

-- which worked! So, I finished with:

`pip install numpy`

-- which also worked!

Here's a [screen-capture of a few rounds of Deep-echo on OSX](https://drive.google.com/file/d/1APOLWtr_d4yz_ZUZ9Cn_f6pGIkYHevM_/view?usp=sharing).


