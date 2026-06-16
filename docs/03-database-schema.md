# DIVI - Database Schema Overview

## Core Tables (PostgreSQL)

### Users & Authentication
- `users`: id, username, email, phone, password_hash, display_name, bio, profile_pic_url, cover_pic_url, last_seen, online_status, created_at, privacy_settings
- `sessions`: id, user_id, device_id, device_info, push_token, last_active, created_at

### Chats & Messages
- `chats`: id, type (one_to_one, secret, self, group), created_at
- `chat_members`: chat_id, user_id, role, joined_at, last_read_message_id
- `messages`: id, chat_id, sender_id, type, content_encrypted, media_id, reply_to_id, forwarded_from, created_at, edited_at, deleted_for_everyone
- `message_status`: message_id, user_id, status (sent, delivered, seen), updated_at

### Media Vault
- `media_files`: id, owner_id, chat_id, storage_path, type, size, duration, thumbnail_path, category, created_at

### Channels & Communities
- `channels`: id, owner_id, name, username, description, type, profile_pic, cover_pic, created_at
- `channel_members`: channel_id, user_id, role
- `communities`: id, name, owner_id, created_at
- `community_rooms`: id, community_id, name, topic

### Bots
- `bots`: id, owner_id, name, username, description, webhook_url, token_hash
- `bot_permissions`: bot_id, scope
- `bot_connections`: bot_id, target_type, target_id

### Stories & Gamification
- `stories`: id, user_id, type, media_id, text_content, created_at, expires_at
- `story_views`: story_id, viewer_id, viewed_at
- `story_reactions`: story_id, user_id, reaction_type
- `streaks`: user_id, chat_id, current_streak, longest_streak, last_interaction_date
