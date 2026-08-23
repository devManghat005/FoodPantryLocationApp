# Licking County Food Pantry Network

<p align="center">
  <img src="assets/images/fpn-logo-white-background.png" alt="Licking County Food Pantry Network" width="350">
</p>

<p align="center">
  A mobile application helping residents of Licking County, Ohio
  find local food pantries, explore available services, and stay
  informed about changes across the pantry network.
</p>

<p align="center">
  <strong>Built for a real community partner. Designed around real community needs.</strong>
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

<table>
<tr>
<td width="50%" valign="middle">

### Find Nearby Pantries

Explore food pantry locations through an interactive map and quickly identify nearby resources.

Users can:

- Browse pantry locations on a map
- Search for pantries
- View pantry addresses
- Check current operating status
- Navigate to pantry locations

</td>

<td width="50%" align="center">

<img src="assets/gifs/FPN-User-General-Search.gif" alt="Finding nearby food pantries" width="300">

</td>
</tr>

<tr>
<td width="50%" align="center">

<img src="assets/gifs/FPN-User-Filtering.gif" alt="Filtering pantry information" width="300">

</td>

<td width="50%" valign="middle">

### Filter Pantries

Filter food pantries according to your preferences and quickly find the resources that are most relevant to you.

Each pantry can provide:

- Hours of operation
- Seasonal availability
- Available food categories
- Current operating status
- Temporary closures
- Location information

</td>
</tr>

<tr>
<td width="50%" valign="middle">

### Announcements

Stay informed about changes across the food pantry network.

Announcements can communicate:

- Pantry closures
- Schedule changes
- Events
- General network updates

Announcements may apply to the entire network or to individual pantries.

</td>

<td width="50%" align="center">

<img src="assets/gifs/FPN-User-Notifications.gif" alt="Viewing pantry announcements" width="300">

</td>
</tr>

<tr>
<td width="50%" align="center">

<img src="assets/gifs/FPN-Admin-General.gif" alt="Administrative pantry management" width="300">

</td>

<td width="50%" valign="middle">

### Administrative Management

Authorized administrators can manage pantry information directly through the application.

Administrators can manage:

- Pantry locations
- Addresses
- Operating hours
- Seasonal availability

</td>
</tr>

<tr>
<td width="50%" valign="middle">

### Inventory Management

Administrators can update pantry inventory information to help community members understand what resources are currently available.

</td>

<td width="50%" align="center">

<img src="assets/gifs/FPN-Admin-Inventory.gif" alt="Administrative inventory management" width="300">

</td>
</tr>

<tr>
<td width="50%" align="center">

<img src="assets/gifs/FPN-Admin-Notifications.gif" alt="Administrative announcement management" width="300">

</td>

<td width="50%" valign="middle">

### Network Announcements

Administrators can create and manage announcements for the pantry network or individual pantry locations.

This allows important updates to be communicated directly through the application.

</td>
</tr>

</table>

---

## Technology

**Frontend:**

<p>
  <img src="https://img.shields.io/badge/-React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/-Expo-000020?style=for-the-badge&logo=expo&logoColor=white" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/-Expo%20Router-000020?style=for-the-badge&logo=expo&logoColor=white" />
</p>

**Backend:**

<p>
  <img src="https://img.shields.io/badge/-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

**Maps & Location:**

<p>
  <img src="https://img.shields.io/badge/-React%20Native%20Maps-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/-Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/-Apple%20Maps-000000?style=for-the-badge&logo=apple&logoColor=white" />
</p>

**Testing & Deployment:**

<p>
  <img src="https://img.shields.io/badge/-Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" />
  <img src="https://img.shields.io/badge/-Expo%20EAS-000020?style=for-the-badge&logo=expo&logoColor=white" />
</p>

---

## Architecture

The application follows a client–backend architecture built around **React Native** and **Supabase**.

<p align="center">
  <img src="assets/images/system-architecture.jpg" alt="App System Architecture" width="900">
</p>

The application uses PostgreSQL for structured pantry data, Supabase Auth and Row-Level Security for administrative access, and Supabase Realtime to synchronize changes with connected clients.

---

## Real-Time Synchronization

The application uses **Supabase Realtime** to synchronize pantry information between administrators and connected users.

When an administrator updates pantry information, the change is propagated to connected clients without requiring users to manually refresh the application.

This allows information such as:

- Operating status
- Hours of operation
- Inventory
- Seasonal availability
- Announcements

to remain synchronized across the application.

---

## System Documentation

For detailed technical documentation, see: [SYSTEM_DOCS.md](https://github.com/TaemnLee/FoodPantryLocationApp/blob/main/SYSTEM_DOCS.md)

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
**Bach Nguyen · Taemin Lee · Hieu Tran · Cheryl Nguyen · Dev Manghat**

## License
This project was developed for the **Licking County Food Pantry Network of Ohio, USA and Denison University.**