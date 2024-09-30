# Mamba

## Table of Contents
- [Installation](#installation)
- [Configuration](#configuration)
- [Implementation](#implementation)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)

## Installation

### Base Image
We use `python:3.11-slim` as the base image for a lightweight container with necessary Python functionalities:
```Dockerfile
FROM python:3.11-slim
ENV DEBIAN_FRONTEND=noninteractive
