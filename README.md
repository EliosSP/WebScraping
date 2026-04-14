# Reddit Deep Scraper & Sentiment Analyzer

A Python tool designed for UX Researchers, Product Designers, and Data Enthusiasts to extract deep insights from Reddit discussions. 

This script scrapes Reddit posts along with all their nested comments (replies to replies) and performs an automated sentiment analysis on every piece of text using the NLTK VADER lexicon. The output is a clean CSV file ready for qualitative and quantitative data analysis.

This tool was created based on an original idea by Tommaso Boccaletti.

## 🚀 Features

- **Deep Scraping:** Recursively extracts top-level comments and all nested replies.
- **Sentiment Analysis:** Automatically calculates a sentiment score (from -1.0 to 1.0) for both the main post and every single comment.
- **Context Awareness:** Identifies whether a comment is a direct reply to the original post or a reply to another user.
- **No API Keys Required:** Uses standard JSON requests to fetch data without needing complex Reddit API setup.
- **Safe Requesting:** Built-in delays to respect Reddit's server limits.

## 📋 Prerequisites

You need Python 3 installed on your machine. You will also need to install the required external libraries:

```bash
pip install requests nltk

Column,Description
subreddit,The name of the subreddit.
post_id,The unique ID of the original post.
post_title,The title of the post.
post_url,The URL of the post.
post_sentiment_score,Overall sentiment score of the post's title and body.
comment_id,Unique ID of the comment.
comment_is_reply,"""Yes"" if it's a reply to another comment, ""No"" if it replies directly to the post."
comment_author,Username of the comment author.
comment_score,Upvotes/downvotes score of the comment.
comment_body,The actual text of the comment.
comment_sentiment_score,Sentiment score of the specific comment.
