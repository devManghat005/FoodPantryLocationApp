# Licking County Food Pantry Network

<p align="center">
  <img src="assets/images/fpn-logo.png" alt="Licking County Food Pantry Network" width="350">
</p>

<p align="center">
  A mobile application helping residents of Licking County, Ohio find local food pantries,
  explore available services, and stay informed about real-time updates.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%20Native-0.81-61DAFB?style=flat&logo=react&logoColor=white">
  <img src="https://img.shields.io/badge/Expo-54-000020?style=flat&logo=expo&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20Android-333333?style=flat">
</p>

---

## Overview

The **Licking County Food Pantry Network** mobile application was developed in collaboration with the Licking County Food Pantry Network to make food assistance information more accessible to community members.

The application brings pantry locations, operating schedules, food availability, announcements, and administrative updates into a single mobile experience.

---

## Features

### Find Nearby Pantries

Explore food pantry locations through an interactive map and quickly identify nearby resources.

<p align="center">
  <img src="assets\gifs\FPN-User-General-Search.gif" alt="Finding nearby food pantries" width="800">
</p>

Users can:

- Browse pantry locations on a map
- Search for pantries
- View pantry addresses
- Check current operating status
- Navigate to pantry locations

---

### Pantry Information

View detailed information about individual food pantries in one place.

<p align="center">
  <img src="assets\gifs\FPN-User-Filtering.gif" alt="Filtering pantry information" width="800">
</p>

Each pantry can provide:

- Hours of operation
- Seasonal availability
- Available food categories
- Current operating status
- Temporary closures
- Location information

---

### Announcements

Stay informed about changes across the food pantry network.

<p align="center">
  <img src="assets\gifs\FPN-User-Notifications.gif" alt="Viewing pantry announcements" width="800">
</p>

Announcements can communicate:

- Pantry closures
- Schedule changes
- Events
- General network updates

Announcements may apply to the entire network or to individual pantries.

---

### Real-Time Updates

Pantry information is synchronized through **Supabase Realtime**, allowing updates made by administrators to appear in connected clients without requiring users to manually refresh.

---

### Administrative Management

Authorized administrators can manage pantry information directly through the application.

<p align="center">
  <img src="docs/gifs/admin.gif" alt="Administrative pantry management" width="800">
</p>

Administrators can manage:

- Pantry locations
- Addresses
- Operating hours
- Seasonal availability
- Inventory information
- Announcements

---

## Technology

| Area | Technology |
|---|---|
| Mobile Framework | React Native / Expo |
| Language | TypeScript |
| Navigation | Expo Router |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Maps | React Native Maps |
| Mapping APIs | Google Maps / Apple Maps |
| Realtime Data | Supabase Realtime |
| Testing | Jest |
| Deployment | Expo Application Services (EAS) |

---

## Architecture

The application follows a client–backend architecture built around React Native and Supabase.

```text
┌─────────────────────────────┐
│      React Native App       │
│                             │
│  Home · Map · Announcements │
│         · Admin             │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│           Supabase          │
│                             │
│  PostgreSQL · Auth · RLS    │
│         · Realtime          │
└──────────────┬──────────────┘
               │
               ▼
      Pantry Network Data

```
The application uses PostgreSQL for structured pantry data, Supabase Auth and Row-Level Security for administrative access, and Supabase Realtime to synchronize changes with connected clients.

## System Documentation

For detailed technical documentation, see:
```
SYSTEM_DOCS.md
```
The system documentation covers:
- Development environment setup
- Application architecture
- Database schema
- Key files and components
- Authentication and admin access
- Pantry visibility and operating-status logic
- Realtime data synchronization
- Utility scripts
- Deployment and EAS configuration

## Project Context

This project was developed as a Software Engineering project at Denison University in collaboration with the Licking County Food Pantry Network.

The project focused on building a practical technology solution for a community partner while applying software engineering principles across mobile development, backend systems, database design, testing, and deployment.

## Team
**Bach Nguyen · Taemin Lee · Dev Manghat · Cheryl Nguyen · Hieu Tran**

## License
This project was developed for the Licking County Food Pantry Network of Ohio, USA and Denison University.