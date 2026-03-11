# Ruby Gigs – Backend Heavy Roadmap

## Project Goal

Build a developer job board focused on Ruby and backend jobs.
The platform should support job posting, company profiles, developer accounts, job applications, analytics, moderation, and search.

The project is intentionally **database-heavy** to practice backend architecture and relational data modeling.

---

# Core Entities (Database Tables)

## Users

Represents developers and employers.

Fields:

* id
* name
* email
* password_digest
* role (developer, employer, admin)
* location
* bio
* github_url
* linkedin_url
* portfolio_url
* created_at
* updated_at

Relations:

* has_many jobs (if employer)
* has_many applications
* has_many bookmarks
* has_many notifications

---

## Companies

Fields:

* id
* name
* slug
* description
* website
* location
* company_size
* founded_year
* logo_url
* verified
* created_at
* updated_at

Relations:

* has_many jobs
* has_many company_members

---

## Company Members

Fields:

* id
* company_id
* user_id
* role (owner, recruiter, editor)
* created_at

---

## Jobs

Fields:

* id
* company_id
* title
* description
* employment_type (full_time, part_time, contract)
* experience_level (junior, mid, senior)
* salary_min
* salary_max
* currency
* remote_type (remote, hybrid, onsite)
* location
* status (draft, published, archived)
* views_count
* expires_at
* created_at
* updated_at

Relations:

* belongs_to company
* has_many job_skills
* has_many skills through job_skills
* has_many applications
* has_many bookmarks
* has_many job_tags

---

## Skills

Fields:

* id
* name
* slug
* created_at

Examples:

* ruby
* rails
* postgres
* redis
* docker

---

## Job Skills (Join Table)

Fields:

* id
* job_id
* skill_id

---

## Tags

Fields:

* id
* name
* slug

Examples:

* backend
* api
* microservices
* fintech
* startup

---

## Job Tags

Fields:

* id
* job_id
* tag_id

---

## Applications

Fields:

* id
* job_id
* user_id
* cover_letter
* resume_url
* status (pending, reviewed, rejected, accepted)
* created_at
* updated_at

Relations:

* belongs_to user
* belongs_to job

---

## Bookmarks (Saved Jobs)

Fields:

* id
* user_id
* job_id
* created_at

---

## Notifications

Fields:

* id
* user_id
* type
* message
* read_at
* created_at

Examples:

* application_viewed
* new_job_match
* job_expiring

---

## Reviews (Company Reviews)

Fields:

* id
* company_id
* user_id
* rating
* title
* content
* created_at

---

## Job Views

Fields:

* id
* job_id
* ip_address
* user_id (nullable)
* viewed_at

Purpose:
Track analytics.

---

## Search Logs

Fields:

* id
* user_id
* query
* filters_json
* results_count
* created_at

---

# Core Features

## Authentication

* user registration
* login / logout
* password reset
* role based permissions

Roles:

* developer
* employer
* admin

---

# Job Posting System

Employers can:

* create job
* edit job
* publish job
* archive job
* extend expiration

Features:

* add skills
* add tags
* salary ranges
* remote filters

---

# Job Discovery

Developers can:

* browse jobs
* search jobs
* filter jobs
* bookmark jobs
* apply to jobs

Filters:

* location
* remote
* salary range
* skill
* experience level
* company

---

# Search System

Implement:

* keyword search
* tag search
* skill filtering
* location filtering

Advanced:

* trending searches
* most searched skills

---

# Application System

Developers can:

* apply to job
* upload resume
* send cover letter

Employers can:

* view applications
* update application status
* leave internal notes

---

# Bookmarking

Developers can:

* save jobs
* view saved jobs
* remove bookmarks

---

# Company Profiles

Company page includes:

* description
* jobs
* reviews
* tech stack

---

# Company Reviews

Developers can:

* rate company
* write review

Admin moderation required.

---

# Notifications

Examples:

* application status updated
* job expiring soon
* new job matching saved skills

---

# Analytics (Important Backend Practice)

Track:

* job views
* application rate
* popular skills
* most viewed companies
* search trends

Possible tables:

* job_views
* search_logs

---

# Admin Panel

Admin can:

* ban users
* remove jobs
* moderate reviews
* verify companies

Admin dashboards:

* total jobs
* total companies
* total applications
* trending skills

---

# Background Jobs

Use background workers for:

* sending emails
* job expiration cleanup
* recommendation generation
* analytics aggregation

Examples:

* ExpireJobsWorker
* SendApplicationEmailWorker
* TrendingSkillsWorker

---

# Advanced Backend Features

## Job Recommendation System

Based on:

* user's skills
* past searches
* bookmarked jobs

Tables used:

* search_logs
* bookmarks
* skills

---

## Trending Skills

Calculate:

* most used skills in jobs
* most searched skills

---

## Rate Limiting

Prevent spam:

* job posting limits
* application limits

---

## Moderation Queue

Table:

ModerationItems

Fields:

* id
* item_type
* item_id
* status
* reviewed_by
* created_at

Used for:

* job posts
* reviews

---

# API Layer (Optional)

If you want to go deeper backend:

Endpoints:

* GET /jobs
* GET /jobs/:id
* POST /applications
* POST /bookmarks
* GET /companies
* GET /skills

---

# Performance Challenges

Things to practice:

* indexing
* N+1 queries
* pagination
* caching

Indexes to add:

* jobs(title)
* jobs(location)
* job_skills(skill_id)
* applications(job_id)
* bookmarks(user_id)

---

# Possible Stack

Backend:

* Ruby
* Ruby on Rails or Sinatra

Database:

* PostgreSQL

Queue:

* Sidekiq

Cache:

* Redis

Search (optional advanced):

* Elasticsearch
* Meilisearch

---

# Bonus Hardcore Backend Features

If you really want to push it:

* job recommendation ML prototype
* GraphQL API
* event driven notifications
* audit logs for all admin actions
* job salary statistics

---

# Final Goal

By the end you will have practiced:

* relational database design
* complex joins
* background processing
* search systems
* analytics pipelines
* moderation systems
* production-like backend architecture
