# RabbtMQ Explorer

A terminal UI to monitor [RabbitMQ](https://www.rabbitmq.com/) queues in real
time. Watch multiple broker connections at once, with dynamic queue discovery
and a keyboard-driven [rich](https://github.com/Textualize/rich) interface.

## Features

- Live view of queues and message rates across one or more connections
- Dynamic discovery of queues via the RabbitMQ management API
- Multi-connection support, switchable from the keyboard
- Terminal UI built with `rich`

## Installation

```bash
git clone https://github.com/LorenzoTullini/RabbtMQ_Explorer.git
cd RabbtMQ_Explorer
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

On first run you can add a connection; settings are stored under `config/`.

## Requirements

Python 3.6+ and the packages in [`requirements.txt`](requirements.txt): `pika`,
`rich`, `requests`, `keyboard`.
