Based on https://github.com/alexcaoys/notes-superbird

## Install superbird-tool
	git clone https://github.com/thinglabsoss/superbird-tool
    python3 -m venv .venv 
    source .venv/bin/activate
    python3 -m pip install git+https://github.com/superna9999/pyamlboot
    ./superbird_tool.py --find_device

## Restore partitions with unbrick tool
https://github.com/err4o4/spotify-car-thing-reverse-engineering/issues/30#issuecomment-2161567419

Power device with 1 and 4 buttons pressed

	./superbird_tool.py --burn_mode
	chmod +x ../files/Carthing/Unbrick/update
	../files/Carthing/Unbrick/update bulkcmd "mmc dev 1"
	../files/Carthing/Unbrick/update bulkcmd "amlmmc key"
	../files/Carthing/Unbrick/update mwrite ../files/Carthing/Unbrick/unbrick.bin mem 0x1080000 normal
	../files/Carthing/Unbrick/update bulkcmd "mmc write 0x1080000 0 125000"

Wait 10 sec and unplug

## Restore from dump
	 ./superbird_tool.py --restore_device ../files/dump/

Wait 10 sec and unplug
