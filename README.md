<p align="left">
  <img src="logo.png" alt="MaizeRooms logo" width="180">
</p>

# MaizeRooms

MaizeRooms is a sublease marketplace for University of Michigan students. It brings listings, availability, photos, and conversations into one place, helping students find housing that fits their schedule or connect with someone interested in their space.

Students can use this guide to find or advertise a room. Developers with source access can jump to [Local development](#local-development) for setup instructions.

**[Visit MaizeRooms](https://maizerooms.com/)** · **[Get support](https://maizerooms.com/support)**

## Table of contents

- [Quickstart](#quickstart)
- [Usage examples](#usage-examples)
- [Features](#features)
- [FAQ](#faq)
- [Support](#support)
- [Local development](#local-development)
- [Architecture](#architecture)

## Quickstart

No installation is required to use the website.

1. Open [MaizeRooms](https://maizerooms.com/) and browse listings.
2. Set your budget, dates, and room preferences. Open a listing to review its photos, rent, and availability.
3. Create an account with your `@umich.edu` email and confirm your email address to save favorites, message other users, or publish a listing.

To advertise a space, start a new listing and enter its details, availability, and photos. Review the information before publishing.

MaizeRooms supports discovery and communication. Lease agreements and payments are arranged outside the platform.

## Usage examples

### Find a place for your dates

From the home page, select **Explore listings** to browse available rooms.

![MaizeRooms home page with the Explore listings button above the room listings](Browse_Listings.gif)

Suppose you need a room from May 1 through July 31 and can spend up to $900 per month.

1. Open the housing filters and set your maximum monthly rent to $900.
2. Enter May 1 as your start date and July 31 as your end date. Apply the filters. A room that costs $850 but is available only in June falls outside this search.
3. If you need a particular number of bedrooms or bathrooms, select those preferences to narrow the results.

### Open a listing from the map

Select a listing on the map and open its details. Browse its photos, check the rent and availability, and save it to your favorites after signing in. The map gives an approximate location. Message the person who posted the listing if you need an exact address or want to arrange a viewing.

### Build a listing's photo gallery

When advertising a space, select **Create listing** and upload your photos. Crop an image if needed, then drag the photos into your preferred order. Put the image you want renters to see first at the front of the gallery.

### Ask for support

If a photo upload fails, check the file limits in the [FAQ](#faq). If it still fails, open [Support](https://maizerooms.com/support) and describe the file type, its size, and what happened when you tried to upload it.

<details>
<summary>View the MaizeRooms support example</summary>

![MaizeRooms support example](Asking_Support.gif)

</details>

## Features

| Feature | What it helps you do |
| --- | --- |
| Housing filters | Narrow listings by monthly rent, availability dates, bedrooms, and bathrooms. |
| Listing details and photos | Compare spaces before contacting the person who posted them. |
| Map view | Explore approximate locations alongside listing information. |
| Favorites | Keep a shortlist of places to revisit. |
| In-app messaging | Ask questions and discuss a sublease with another user. |
| Listing creation | Advertise a space with dates, pricing, details, and a photo gallery. |
| Reporting and blocking | Flag a concern for review or stop unwanted contact. |

## FAQ

### Why don't my dates return any listings?

The date filter looks for listings whose availability covers your requested period. A listing that overlaps only part of that period may be excluded. Clear the dates or widen your other filters to explore more options.

### My confirmation link expired. What should I do?

If you already confirmed your email, try signing in. Otherwise, return to sign-up to request a new confirmation link. Check your spam folder if the email does not arrive; contact support if the problem continues.

### Why won't a photo upload or let me continue?

Use JPG, PNG, or WebP files no larger than 10 MB each. A listing needs at least three photos to continue and supports up to 25. Convert unsupported formats or reduce oversized files before trying again.

### Why can't I see an exact street address?

Public listings show approximate locations. Ask the person who posted the listing for any address or viewing details you need before making arrangements.

### What if a listing or message seems suspicious?

Use the report option on the listing or user, and block unwanted contact when appropriate. You can also [contact support](https://maizerooms.com/support) with the relevant details. Email confirmation does not establish property ownership or verify a lease agreement.

## Support

For account, listing, or messaging problems, use the [support page](https://maizerooms.com/support) or email [info@maizerooms.com](mailto:info@maizerooms.com).

## Local development

MaizeRooms is a Next.js application written in TypeScript. The steps below start the web app with a local Supabase instance and sample listings.

### Prerequisites

- Access to the project repository and a local copy of the source.
- Node.js 24 and npm. Run `node --version` to confirm the major version is 24.
- Docker installed and running. Run `docker info` to check that the Docker engine responds.
- The development configuration for your checkout. Ask a project maintainer for the environment filename, where to place it, and the settings for any photo, email, or map features you plan to test.

### Start the app

1. Open a terminal in the web application directory containing `package.json` and `package-lock.json`. Install the dependencies recorded in the lockfile.

   ```bash
   npm ci
   ```

2. Start the local Supabase services, then check their status.

   ```bash
   npx supabase start
   npx supabase status
   ```

3. Place the development configuration in the location specified for your checkout. Before loading sample data, check that the configured Supabase endpoint points to the local instance reported in step 2. If it points to a hosted project, correct the configuration first.

4. Load sample listings, then start the development server.

   ```bash
   npm run seed
   npm run dev
   ```

5. Open [localhost:3000](http://localhost:3000/), or the local address printed by the server. Browse the sample listings and open one to check that the app can read from the local database.

### Troubleshoot the local setup

| Symptom | What to check |
| --- | --- |
| Supabase fails to start | Confirm Docker is running with `docker info`, then retry `npx supabase start`. |
| The app opens but sample listings are missing | Check the local endpoint in the app configuration and review the seed command’s output for errors. Restart the development server after changing configuration. |
| Listings load but a map, photo upload, or email fails | Check with a maintainer that the corresponding service is enabled and configured for your development environment. |

When you finish, press `Ctrl+C` in the server terminal. Run `npx supabase stop` from the same project directory to stop the local services.

## Architecture

MaizeRooms uses a Next.js and TypeScript web application with supporting services for accounts, stored data, images, email, and maps. This diagram groups those parts by responsibility.

```mermaid
flowchart TD
    U["Students and visitors"] -->|"Browse and interact"| W

    subgraph M["MaizeRooms web application"]
        W["Web interface"] <-->|"User actions and results"| A["Application services"]
    end

    W <-->|"Sign-in and live updates"| D[("Account and app data")]
    A <-->|"Read and save information"| D
    A <-->|"Manage images"| P[("Photo storage")]
    A -->|"Send notifications"| E["Email service"]
    W <-->|"Display locations"| G["Map service"]
```

The web interface presents listings and conversations. Application services handle requests and coordinate changes. Account and data services retain user, listing, and conversation information; photo storage holds uploaded images. Email and maps support notifications and location context.
