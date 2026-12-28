# DevSecOps Security Pipeline

## Overview

This project demonstrates the integration of security practices
into a DevOps workflow using Docker, Trivy and GitHub Actions.

The objective is to understand how security vulnerabilities
can be identified in container images and application projects.

## Technologies Used

- Linux (Ubuntu on WSL2)
- Docker
- Nginx
- Trivy
- Git
- GitHub CLI

## Work Completed

- Created a simple HTML web application.
- Containerized the application using Docker.
- Configured a Dockerfile and .dockerignore.
- Built and ran a Docker container.
- Verified application availability using curl.
- Scanned the Nginx base image using Trivy.
- Scanned the custom Docker image using Trivy.

## Initial Security Findings

Trivy identified:

- 9 HIGH vulnerabilities
- 0 CRITICAL vulnerabilities

The findings were inherited from the Nginx Alpine base image.

The vulnerabilities are being investigated as part of the
project's security assessment.

## Upcoming Work

- Filesystem vulnerability scanning.
- Configuration and secret scanning.
- GitHub Actions security automation.
- Security gates and vulnerability remediation.

## Project Status

In Progress