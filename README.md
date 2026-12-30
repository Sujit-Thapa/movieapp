# Cine Ghar

A movie browsing app built with React Native and Expo. Find films, read their details and see what people search for most.

## Features

- **Browse:** a home screen of popular movies from TMDB
- **Search:** results appear as you type, with a short delay to limit API requests
- **Trending:** the five most searched movies, counted in Appwrite
- **Movie details:** rating, runtime, genres, overview, budget, revenue and production companies

The Saved and Profile tabs are placeholders, and the play button on the details screen isn't connected yet.

## Built with

- React Native 0.81, Expo SDK 54 and TypeScript
- Expo Router for file-based navigation
- NativeWind for Tailwind CSS styling
- [TMDB](https://www.themoviedb.org) for movie data
- [Appwrite](https://appwrite.io) for search counts

## Run it locally

You need Node.js, a free TMDB account and an Appwrite Cloud project.

1. Clone the repo and install its packages:

   ```bash
   git clone https://github.com/Sujit-Thapa/movieapp.git
   cd movieapp
   npm ci
   ```

2. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

3. Fill in `.env`:

   | Variable | Value |
   | --- | --- |
   | `EXPO_PUBLIC_MOVIE_API_KEY` | TMDB API Read Access Token |
   | `EXPO_PUBLIC_APPWRITE_PROJECT_ID` | Appwrite project ID |
   | `EXPO_PUBLIC_APPWRITE_DATABASE_ID` | Appwrite database ID |
   | `EXPO_PUBLIC_APPWRITE_COLLECTION_ID` | Appwrite collection ID |

   Expo includes `EXPO_PUBLIC_` values in the built app, so don't use them for private secrets.

4. Start the app:

   ```bash
   npx expo start
   ```

   Then open it in an iOS simulator, an Android emulator or on your phone.

### Appwrite collection

The collection needs these attributes, and the app needs permission to read, create and update documents:

| Attribute | Type |
| --- | --- |
| `searchTerm` | String |
| `movie_id` | Integer |
| `title` | String |
| `count` | Integer |
| `poster_url` | String or URL |

## Project structure

```text
app/          Screens and navigation
components/   Movie cards and search bar
services/     TMDB and Appwrite requests, and the useFetch hook
constants/    Icons and images
interfaces/   TypeScript types
```

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.
