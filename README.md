# Pantry App

A personal pantry tracker that uses AI to suggest recipes 
based on ingredients you already have in your pantry (hence the name of the app). This app was inspired by me having to learn to cook with stuff we already have.

## Tech Stack
- Next.js 14 (App Router)
- TypeScript
- Supabase (database + auth)
- Tailwind CSS
- Claude API (Haiku)
- Vercel (deployment)

## Planned Features
- Email/password sign-in via Supabase Auth
- Add and delete pantry ingredients
- AI-powered recipe suggestions based on current pantry
- Save favorite recipes
- Protected routes uch that all data private to signed-in user

## Pages / Routes
| Route | Description |
|---|---|
| `/login` | Sign in / sign up |
| `/pantry` | View and manage your pantry items |
| `/suggest` | Get AI recipe suggestions from your pantry |
| `/saved` | View your saved recipes |

## Database Schema (initial)

### pantry_items
| Column | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| user_id | uuid | References auth.users |
| name | text | Ingredient name |
| category | text | e.g. protein, vegetable, sauce |
| created_at | timestamp | Auto-generated |

### saved_recipes
| Column | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| user_id | uuid | References auth.users |
| title | text | Recipe name |
| description | text | AI-generated recipe summary |
| ingredients | text[] | Ingredients used |
| created_at | timestamp | Auto-generated |

## Auth Flow
Users sign in with email and password via Supabase Auth. 
All routes except `/login` are protected. Pantry items and 
saved recipes are scoped to the signed-in user via user_id.

## API Usage
Custom Next.js server-side route `/api/suggest` sends the 
user's pantry items to Claude Haiku and returns recipe 
suggestions. API key is never exposed to the client.

## Known Issues
None yet as the project in initial setup phase.

## Future Improvements
- Filter pantry by category
- Save full recipe instructions
- Weekly meal planning view
- Nutrition (but not sure how to do that)
- Calories tracking
- Expand into fitness app because this is really future scoped

## Reflection
To be completed at project end.