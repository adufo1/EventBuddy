# Milestone 1 - EventBuddy (Unit 7)

## Table of Contents

1. [Overview](#Overview)
2. [Product Spec](#Product-Spec)
3. [Wireframes](#Wireframes)

## Overview

### Description

EventBuddy is an Android app designed to help college students discover campus events, club meetings, concerts, and other activities. Users can browse upcoming events, view event details, save their favorite events, and keep track of when and where activities are happening. The goal is to make it easier for students to get involved on campus and find fun things to do.

### App Evaluation

- **Category:** Social / Entertainment
- **Mobile:** EventBuddy can use mobile features such as location services to help users discover nearby events and notifications to remind them about upcoming activities.
- **Story:** College students may miss campus activities because event information is spread across different websites, social media pages, and flyers. EventBuddy gives students one convenient place to discover events and stay connected to their campus community.
- **Market:** The target audience is college students and young adults who want to find campus events, club meetings, concerts, and local activities.
- **Habit:** Users can open the app regularly to browse upcoming events, search for activities, save events they want to attend, and check event details.
- **Scope:** The first version will focus on browsing events, viewing event details, saving favorite events, and viewing saved events. Search, category filters, location integration, and notifications can be added if time allows.
- **API:** The Ticketmaster Discovery API is a potential source of event information. Campus specific events may need to be entered manually if they are not available through the API.

## Product Spec

### 1. User Features (Required and Optional)

**Required Features**

1. **Browse Upcoming Events:** Users can view a list of upcoming events.
2. **View Event Details:** Users can view an event's name, date, time, location, and description.
3. **Save Favorite Events:** Users can save events they are interested in.
4. **View Saved Events:** Users can access their saved events.

**Optional Features**

1. **Search Events:** Users can search for events by name.
2. **Filter Events:** Users can filter events by categories such as music, sports, and campus activities.
3. **Event Reminders:** Users can receive reminders about upcoming saved events.
4. **Find Nearby Events:** Users can discover events near their location.
5. **API Integration:** The app can retrieve event information from an events API.

### 2. Screen Archetypes

- [ ] **Home / Explore Screen**
  - [ ] User can browse a list of upcoming events with dates and locations
  - [ ] User can tap an event to see more details
  - [ ] (Optional) User can search events and filter by category
- [ ] **Event Details Screen**
  - [ ] User can view the event name, date, time, location, and description
  - [ ] User can save or remove an event from favorites
- [ ] **Saved Events Screen**
  - [ ] User can view all events they saved
  - [ ] User can open a saved event's details or remove it from the list

### 3. Navigation

**Tab Navigation** (Tab to Screen)

- [ ] **Explore Tab:** Opens the Home / Explore screen
- [ ] **Saved Tab:** Opens the Saved Events screen

**Flow Navigation** (Screen to Screen)

- [ ] **Home / Explore Screen**
  - [ ] Tapping an event leads to the Event Details screen
  - [ ] Tapping the Saved tab leads to the Saved Events screen
- [ ] **Event Details Screen**
  - [ ] Tapping Back returns to the previous screen
  - [ ] Tapping Save Event adds the event to Saved Events
  - [ ] Tapping Remove from Saved removes the event from Saved Events
- [ ] **Saved Events Screen**
  - [ ] Tapping a saved event leads to the Event Details screen
  - [ ] Removing an event updates the saved list
  - [ ] Tapping the Explore tab returns to the Home / Explore screen

## Wireframes

<img src="hand_wireframes.jpg" width=600>

### [BONUS] Digital Wireframes & Mockups

<img src="eventbuddy_wireframes.png" width=900>

1. **Home / Explore:** Search bar, category filters (All, Music, Sports, Campus), and a list of event cards with a heart button to save.
2. **Event Details:** Event image, name, date, time, location, description, and a Save Event button. The back arrow returns to the previous screen.
3. **Saved Events:** List of saved events with an X to remove each one. Shows "No saved events yet" when the list is empty.

The bottom tab bar switches between Explore and Saved on every screen.

### [BONUS] Interactive Prototype

<!-- Add a link or GIF of your interactive prototype here -->

<br>

# Milestone 2 - Build Sprint 1 (Unit 8)

## GitHub Project board

[Add screenshot of your Project Board with three milestones visible in this section]

## Issue cards

- [Add screenshot of your Project Board with the issues that you've been working on for this unit's milestone]
- [Add screenshot of your Project Board with the issues that you're working on in the NEXT sprint. It should include issues for next unit with assigned owners.]

## Issues worked on this sprint

- List the issues you completed this sprint
- [Add giphy that shows current build progress for Milestone 2]

<br>

# Milestone 3 - Build Sprint 2 (Unit 9)

## GitHub Project board

[Add screenshot of your Project Board with the updated status of issues for Milestone 3]

## Completed user stories

- List the completed user stories from this unit
- List any pending user stories / any user stories you decided to cut from the original requirements

[Add video/gif of your current application that shows build progress]

## App Demo Video

- Embed the YouTube/Vimeo link of your Completed Demo Day prep video
