# Day 1 – Docker Image Optimization & Security Hardening

**Project:** Claims Application  
**Activity:** Docker Image Optimization  
**Status:** Optimization completed

## 1. Repository Setup

- Forked the original GitHub repository into my GitHub account.
- Cloned the forked repository to my local development environment.
- Navigated to the project directory containing the Dockerfile.
- Reviewed the existing Dockerfile and established the baseline image size.

## 2. Baseline Docker Image Build

Built the initial Docker image without optimization.

**Command:**

```bash
docker build -t claims-app:tag1 .
```

**Initial Image Details:**

| Property | Value |
|---|---|
| Image Name | `claims-app:tag1` |
| Image ID | `7c8954284db5` |
| Image Size | 1.75 GB |
| Disk Usage | 456 MB |

## 3. Dockerfile Optimization & Security Improvements

Implemented the following improvements to reduce image size and strengthen container security.

### 3.1 Multi-Stage Build
- Introduced a multi-stage Docker build process.
- Separated the build environment from the runtime environment.
- Excluded unnecessary build dependencies from the final image.
- Reduced the final image footprint.

### 3.2 Non-Root User Configuration
- Configured the container to run using a dedicated non-root user.
- Avoided running the application with root privileges.
- Reduced potential security risks associated with container execution.

### 3.3 Selective File Copying
- Updated Dockerfile instructions to copy only application-required files.
- Avoided including unnecessary files and development artifacts.
- Reduced the final image size and unnecessary image contents.

## 4. Optimized Docker Image Build

Rebuilt the Docker image after implementing the optimizations.

**Command:**

```bash
docker build -t claims-app:tag2 .
```

**Optimized Image Details:**

| Property | Value |
|---|---|
| Image Name | `claims-app:tag2` |
| Image ID | `9927d8ac9b2d` |
| Image Size | 252 MB |
| Disk Usage | 60.6 MB |

## 5. Before vs. After Performance Comparison

| Metric | Before | After |
|---|---:|---:|
| Image Size | 1.75 GB | 252 MB |
| Disk Usage | 456 MB | 60.6 MB |

**Image Size Reduction:**

- Initial image size: 1.75 GB
- Optimized image size: 252 MB
- Approximate reduction: **85.6%**

The Dockerfile optimizations significantly reduced the image footprint, resulting in a smaller and more efficient container image.

**Key Achievement:** Reduced the Docker image size from **1.75 GB to 252 MB (approximately 85.6% reduction)** using multi-stage builds, non-root user configuration, and selective file copying.