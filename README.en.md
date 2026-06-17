# Remote Power Control Web

A lightweight Python web application for remotely triggering a GPIO-based restart or reset using a browser.

## Features

- Web-based login page
- `Restart` button on the dashboard
- Sending a restart signal by activating the GPIO pin via the `/execute` request
- Basic Prometheus-compatible metrics via the `/metrics` page
- Configuration support via `config.txt`

## Requirements

- Python 3.11 or later
- `periphery` module (for GPIO control)

## Installation

1. Navigate to the project directory:

```bash
cd Linux-GPIO-Remote-Reset
```

2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Copy the `config.example.txt` file and edit it as needed:

```bash
copy config.example.txt config.txt
```

4. Run the `Linux-GPIO-Remote-Reset.py` file:

```bash
python Linux-GPIO-Remote-Reset.py
```

## Usage

- Open `http://localhost:8000` in your browser.
- The default username is `admin`, and the password is `admin`.
- After logging in, click the `Restart` button on the dashboard.
- To view metrics, use `http://localhost:8000/metrics`; the username and password are both `metrics`.

## Notes

- The `periphery` module must be installed for physical GPIO control.
- If `periphery` is not installed, the project will only run the web interface but will not provide actual GPIO output.
- The values in `config.txt` are, in order:
  1. HOST
  2. PORT
  3. USERNAME
  4. PASSWORD
  5. METRICS_USERNAME
  6. METRICS_PASSWORD
