# Local Web Server

The [`webpy`](https://github.com/kent37/noise-monitor/tree/master/webpy) directory contains code for a simple web server based on [`web.py`](http://webpy.org/).

## Installation
- The server requires [`web.py`](http://webpy.org/)
  - Install with `sudo pip install web.py`
  - If you don't have `pip` installed, get it with `sudo apt-get install python-pip`.
- Copy the `webpy` directory from this repository to a directory on your RPi.
- Edit `webpy/config.py` so `base_path` points to the directory containing your `logs` and `bkup` directories.

## Use
- Start the server with `nohup python code.py > /dev/null &`
- This will start a web server listening on port 8080.
- Browse to `http://<rpi address>:8080` to see available dates.
- Clicking on a date will show noise measurements for that date.

A full day has _a lot_ of data, be patient!