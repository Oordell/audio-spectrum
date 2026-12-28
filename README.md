# Audio Spectrum

A minimal, colorful live audio spectrum for your microphone. Frequency (20 Hz–20 kHz) runs across, level (dB) runs up.

## Run

Open `index.html` in Chrome or Edge, click **Start listening** and allow the microphone. There is nothing to install.

To avoid being asked for permission each time, serve it locally and open <http://localhost:8000>:

```
python -m http.server 8000 --bind 127.0.0.1
```

## Use

- Choose a microphone from the menu at the top left.
- Point at the plot to read the frequency, nearest note and level.
- Press Space to freeze or resume.

0 dB is digital full scale, not a calibrated sound pressure level. Audio is analysed in the browser and never recorded or sent anywhere.
