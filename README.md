# AI Autonomous Web Agent

An end-to-end AI-powered autonomous web agent built with Streamlit, Gemini API, Tavily, and Supabase.

## Features
- Dynamic planning based on user queries
- Live web search and data extraction
- Supabase PostgreSQL integration for historical runs
- Real-time progress updates in the UI

## Setup

1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and fill in your API keys (Gemini, Tavily, and Supabase).

### Database Setup (Supabase)
1. Create a project at [Supabase](https://supabase.com/).
2. In the Supabase dashboard, go to the **SQL Editor** and run the following snippet to create the required table:
   ```sql
   create table agent_runs (
       id bigint generated always as identity primary key,
       query text not null,
       plan jsonb,
       results jsonb,
       created_at timestamptz default now()
   );

   -- (Demo only) Allow public read/write
   alter table agent_runs enable row level security;

   create policy "Allow public insert" on agent_runs
       for insert to anon
       with check (true);

   create policy "Allow public read" on agent_runs
       for select to anon
       using (true);
   ```
3. Find your **Project URL** and **anon public key** under Project Settings → API and place them in your `.env` file as `SUPABASE_URL` and `SUPABASE_KEY`.

## Running the App
Run the Streamlit app:
```bash
streamlit run app.py
```
