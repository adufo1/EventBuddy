# EventBuddy

## Table of Contents
- [Overview](#overview)
- [App Evaluation](#app-evaluation)
- [Product Spec](#product-spec)
- [Wireframes](#wireframes)

# Overview

## Description
EventBuddy is an Android app designed to help college students discover campus events, club meetings, concerts, and other activities. Users can browse upcoming events, view event details, save their favorite events, and keep track of when and where activities are happening. The goal is to make it easier for students to get involved on campus and find fun things to do.

## App Evaluation

**Category:** Social / Entertainment

**Mobile:** EventBuddy can use mobile features such as location services to help users discover nearby events and notifications to remind them about upcoming activities.

**Story:** College students may miss campus activities because event information is spread across different websites, social media pages, and flyers. EventBuddy gives students one convenient place to discover events and stay connected to their campus community.

**Market:** The target audience is college students and young adults who want to find campus events, club meetings, concerts, and local activities.

**Habit:** Users can open the app regularly to browse upcoming events, search for activities, save events they want to attend, and check event details.

**Scope:** The first version will focus on browsing events, viewing event details, saving favorite events, and viewing saved events. Search, category filters, location integration, and notifications can be added if time allows.

**API:** The Ticketmaster Discovery API is a potential source of event information. Campus-specific events may need to be entered manually if they are not available through the API.

# Product Spec

## 1. User Features

### Required Features
1. **Browse Upcoming Events:** Users can view a list of upcoming events.
2. **View Event Details:** Users can view an event's name, date, time, location, and description.
3. **Save Favorite Events:** Users can save events they are interested in.
4. **View Saved Events:** Users can access their saved events.

### Optional Features
1. **Search Events:** Users can search for events by name.
2. **Filter Events:** Users can filter events by categories such as music, sports, and campus activities.
3. **Event Reminders:** Users can receive reminders about upcoming saved events.
4. **Find Nearby Events:** Users can discover events near their location.
5. **API Integration:** The app can retrieve event information from an events API.

## 2. Screen Archetypes

### Screen 1: Home / Explore
- Displays upcoming events, dates, and locations.
- Allows users to select an event.
- May include search and category filters.

### Screen 2: Event Details
- Displays the event name, date, time, location, and description.
- Includes a button to save or remove an event from favorites.

### Screen 3: Saved Events
- Displays events saved by the user.
- Allows users to open event details or remove saved events.

## 3. Navigation

### Tab Navigation
- **Explore Tab:** Opens the Home / Explore screen.
- **Saved Tab:** Opens the Saved Events screen.

### Flow Navigation

**Home / Explore**
1. Tapping an event opens Event Details.
2. Tapping Saved opens Saved Events.

**Event Details**
1. Tapping Back returns to the previous screen.
2. Tapping Save Event saves the event.
3. Tapping Remove from Saved removes the event.

**Saved Events**
1. Tapping a saved event opens Event Details.
2. Removing an event updates the saved list.
3. Tapping Explore returns to the Home / Explore screen.

## Wireframes

Add pictures of your hand-drawn wireframes to this repository and link them here once uploaded.
