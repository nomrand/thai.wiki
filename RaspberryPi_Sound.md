### Volume

    $ alsamixer

### Sound Test

    $ speaker-test -t sine -f 800

# Text To Speech (TTS)
## Festival
### install

    sudo apt-get install festival

If it has error,

    sudo apt-get --fix-missing install festival

### Say

    echo "hello" | festival --tts