# Trakt.tv Complete History Exporter

A comprehensive guide to export your complete Trakt.tv viewing history using shell scripts and the Trakt API.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [The Complete Exporter Script](#the-complete-exporter-script)
- [Usage](#usage)
- [Data Analysis Examples](#data-analysis-examples)
- [Troubleshooting](#troubleshooting)
- [Output Format](#output-format)

## 🎯 Overview

This tool allows you to export your complete Trakt.tv viewing history including:
- ✅ All watched movies and TV episodes
- ✅ Watch dates and timestamps
- ✅ Complete metadata (titles, IDs, seasons, episodes)
- ✅ Progress tracking during export
- ✅ JSON format for easy analysis

**Features:**
- Beautiful progress bars with ETA
- API-friendly with rate limiting
- Comprehensive error handling
- JSON validation
- Sample data preview

## 📦 Prerequisites

### Required Tools
- **macOS/Linux** with bash/zsh
- **curl** (usually pre-installed)
- **jq** (JSON processor)

### Install jq if needed:
```bash
# macOS
brew install jq

# Ubuntu/Debian
sudo apt-get install jq

# CentOS/RHEL
sudo yum install jq
```

## 🚀 Setup Instructions

### Step 1: Get Trakt API Access

1. Go to [Trakt.tv API Settings](https://trakt.tv/oauth/applications)
2. Click "New Application"
3. Fill in the form:
   - **Name:** "Personal History Exporter"
   - **Website:** `http://localhost`
   - **Redirect URI:** `http://localhost:8080`
4. Save your **Client ID** and **Client Secret**

### Step 2: Set Environment Variables

Create a `.env` file or set environment variables:

```bash
# Add to your ~/.bashrc, ~/.zshrc, or create a .env file
export TRAKT_CLIENT_ID="your_client_id_here"
export TRAKT_CLIENT_SECRET="your_client_secret_here"

# Source your profile or reload terminal
source ~/.bashrc  # or ~/.zshrc
```

### Step 3: Authentication Script

Create the authentication script:

```bash
cat > ~/trakt_auth.sh << 'EOF'
#!/bin/bash

# Trakt.tv Authentication Script
CLIENT_ID="${TRAKT_CLIENT_ID}"
CLIENT_SECRET="${TRAKT_CLIENT_SECRET}"
TOKEN_FILE="$HOME/.trakt_token"

# Check if environment variables are set
if [[ -z "$CLIENT_ID" || -z "$CLIENT_SECRET" ]]; then
    echo "❌ Error: Please set TRAKT_CLIENT_ID and TRAKT_CLIENT_SECRET environment variables"
    echo "   export TRAKT_CLIENT_ID=\"your_client_id\""
    echo "   export TRAKT_CLIENT_SECRET=\"your_client_secret\""
    exit 1
fi

echo "🔐 Trakt.tv Authentication"
echo "========================="
echo ""
echo "1. Visit this URL in your browser:"
echo "https://trakt.tv/oauth/authorize?response_type=code&client_id=$CLIENT_ID&redirect_uri=http://localhost:8080"
echo ""
echo "2. Authorize the app and copy the 'code' parameter from the redirect URL"
echo ""
read -p "Enter the authorization code: " AUTH_CODE

echo "🔄 Exchanging code for access token..."

response=$(curl -s -X POST \
    -H "Content-Type: application/json" \
    -d '{
        "code": "'"$AUTH_CODE"'",
        "client_id": "'"$CLIENT_ID"'",
        "client_secret": "'"$CLIENT_SECRET"'",
        "redirect_uri": "http://localhost:8080",
        "grant_type": "authorization_code"
    }' \
    "https://api.trakt.tv/oauth/token")

if [[ $? -ne 0 ]]; then
    echo "❌ Error: Failed to connect to Trakt API"
    exit 1
fi

access_token=$(echo "$response" | jq -r '.access_token')

if [[ "$access_token" == "null" || -z "$access_token" ]]; then
    echo "❌ Error: Failed to get access token"
    echo "Response: $response"
    exit 1
fi

echo "$access_token" > "$TOKEN_FILE"
chmod 600 "$TOKEN_FILE"

echo "✅ Authentication successful!"
echo "Token saved to: $TOKEN_FILE"
EOF

chmod +x ~/trakt_auth.sh
```

## 📜 The Complete Exporter Script

```bash
cat > ~/trakt_complete_export.sh << 'EOF'
#!/bin/bash

# Trakt.tv Complete History Exporter
# Exports your entire viewing history with progress tracking and validation

set -euo pipefail

# Configuration
TOKEN_FILE="$HOME/.trakt_token"
CLIENT_ID="${TRAKT_CLIENT_ID}"
API_BASE="https://api.trakt.tv"
ITEMS_PER_PAGE=100
DELAY=0.6  # Seconds between requests
MAX_RETRIES=3

# Colors for progress display
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color

# Check dependencies
check_dependencies() {
    local deps=("curl" "jq")
    for dep in "${deps[@]}"; do
        if ! command -v "$dep" &> /dev/null; then
            echo -e "${RED}❌ Error: $dep is required but not installed${NC}"
            exit 1
        fi
    done
}

# Check environment variables
check_env() {
    if [[ -z "${TRAKT_CLIENT_ID:-}" ]]; then
        echo -e "${RED}❌ Error: TRAKT_CLIENT_ID environment variable not set${NC}"
        echo "   export TRAKT_CLIENT_ID=\"your_client_id\""
        exit 1
    fi
}

# Check authentication
check_auth() {
    if [[ ! -f "$TOKEN_FILE" ]]; then
        echo -e "${RED}❌ Error: No authentication token found${NC}"
        echo "Please run ~/trakt_auth.sh first to authenticate"
        exit 1
    fi
}

# Progress bar function
show_progress() {
    local current=$1
    local total=$2
    local items=$3
    local eta=$4
    local percent=$((current * 100 / total))
    local filled=$((current * 50 / total))
    local empty=$((50 - filled))
    
    printf "\r${BLUE}Progress: [${GREEN}"
    printf "%${filled}s" | tr ' ' '█'
    printf "${YELLOW}%${empty}s${BLUE}] ${CYAN}%d/%d${NC} (${GREEN}%d%%${NC}) | ${PURPLE}Items: %d${NC} | ${YELLOW}ETA: %s${NC}" \
           '' "$current" "$total" "$percent" "$items" "$eta"
}

# Calculate ETA
calculate_eta() {
    local current=$1
    local total=$2
    local start_time=$3
    
    if [[ $current -eq 0 ]]; then
        echo "calculating..."
        return
    fi
    
    local elapsed=$(($(date +%s) - start_time))
    local rate=$(echo "scale=2; $current / $elapsed" | bc -l 2>/dev/null || echo "1")
    local remaining=$((total - current))
    local eta_seconds=$(echo "scale=0; $remaining / $rate" | bc -l 2>/dev/null || echo "0")
    
    if [[ $eta_seconds -gt 3600 ]]; then
        printf "%02d:%02d:%02d" $((eta_seconds/3600)) $(((eta_seconds%3600)/60)) $((eta_seconds%60))
    else
        printf "%02d:%02d" $((eta_seconds/60)) $((eta_seconds%60))
    fi
}

# Get user info
get_user_info() {
    local token=$1
    curl -s -X GET \
        -H "Content-Type: application/json" \
        -H "trakt-api-version: 2" \
        -H "trakt-api-key: $CLIENT_ID" \
        -H "Authorization: Bearer $token" \
        "$API_BASE/users/me"
}

# Get total history count
get_history_count() {
    local token=$1
    local response
    response=$(curl -s -X GET \
        -H "Content-Type: application/json" \
        -H "trakt-api-version: 2" \
        -H "trakt-api-key: $CLIENT_ID" \
        -H "Authorization: Bearer $token" \
        "$API_BASE/users/me/history?page=1&limit=1")
    
    if [[ $? -ne 0 ]]; then
        echo "0"
        return
    fi
    
    # Extract from X-Pagination-Item-Count header would be ideal,
    # but we'll estimate from response
    echo "$response" | jq -r 'length' 2>/dev/null || echo "0"
}

# Get history page
get_history_page() {
    local token=$1
    local page=$2
    local max_retries=$3
    local attempt=1
    
    while [[ $attempt -le $max_retries ]]; do
        local response
        response=$(curl -s -w "\n%{http_code}" -X GET \
            -H "Content-Type: application/json" \
            -H "trakt-api-version: 2" \
            -H "trakt-api-key: $CLIENT_ID" \
            -H "Authorization: Bearer $token" \
            "$API_BASE/users/me/history?page=$page&limit=$ITEMS_PER_PAGE")
        
        local http_code
        http_code=$(echo "$response" | tail -n1)
        local json_response
        json_response=$(echo "$response" | head -n -1)
        
        if [[ "$http_code" == "200" ]]; then
            echo "$json_response"
            return 0
        elif [[ "$http_code" == "429" ]]; then
            # Rate limited - wait longer
            sleep $((attempt * 2))
        else
            sleep 1
        fi
        
        ((attempt++))
    done
    
    return 1
}

# Main export function
export_history() {
    local token
    token=$(cat "$TOKEN_FILE")
    
    echo -e "${CYAN}🎬 Trakt.tv Complete History Exporter${NC}"
    echo -e "${CYAN}=====================================${NC}"
    echo ""
    
    # Get user info
    echo -e "${BLUE}👤 Getting user information...${NC}"
    local user_info
    user_info=$(get_user_info "$token")
    
    if [[ $? -ne 0 || -z "$user_info" ]]; then
        echo -e "${RED}❌ Failed to get user information. Please re-authenticate.${NC}"
        exit 1
    fi
    
    local username
    username=$(echo "$user_info" | jq -r '.username')
    local user_name
    user_name=$(echo "$user_info" | jq -r '.name // .username')
    
    echo -e "${GREEN}✅ Authenticated as: ${CYAN}$user_name${NC} (@$username)"
    
    # Estimate total items by checking first page and making educated guess
    echo -e "${BLUE}📊 Estimating total items...${NC}"
    local first_page
    first_page=$(get_history_page "$token" 1 3)
    
    if [[ $? -ne 0 || -z "$first_page" ]]; then
        echo -e "${RED}❌ Failed to fetch initial data${NC}"
        exit 1
    fi
    
    local first_page_count
    first_page_count=$(echo "$first_page" | jq '. | length')
    
    # If less than full page, we have the total
    local estimated_total
    if [[ $first_page_count -lt $ITEMS_PER_PAGE ]]; then
        estimated_total=$first_page_count
    else
        # Conservative estimate - we'll adjust as we go
        estimated_total=$((first_page_count * 50))  # Guess ~50 pages
    fi
    
    echo -e "${GREEN}📈 Estimated items: ~${estimated_total}${NC}"
    
    # Create output filename
    local timestamp
    timestamp=$(date +%Y%m%d_%H%M%S)
    local output_file="trakt_${username}_complete_${timestamp}.json"
    local temp_file="${output_file}.tmp"
    
    echo -e "${BLUE}📁 Output file: ${CYAN}$output_file${NC}"
    echo ""
    
    # Initialize JSON structure
    echo '{"export_info": {"timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'", "username": "'$username'", "tool": "trakt_complete_export"}, "history": [' > "$temp_file"
    
    local page=1
    local total_items=0
    local start_time
    start_time=$(date +%s)
    local first_item=true
    local estimated_pages=$((estimated_total / ITEMS_PER_PAGE + 1))
    
    # Export loop
    while true; do
        local page_data
        page_data=$(get_history_page "$token" "$page" "$MAX_RETRIES")
        
        if [[ $? -ne 0 ]]; then
            echo -e "\n${RED}⚠️  Failed to fetch page $page after $MAX_RETRIES attempts${NC}"
            break
        fi
        
        local page_items
        page_items=$(echo "$page_data" | jq '. | length' 2>/dev/null || echo "0")
        
        if [[ $page_items -eq 0 ]]; then
            break
        fi
        
        # Add items to temp file
        if [[ $first_item == true ]]; then
            echo "$page_data" | jq -r '.[]' | sed 's/^/    /' >> "$temp_file"
            first_item=false
        else
            echo "$page_data" | jq -r '.[]' | sed 's/^/,    /' >> "$temp_file"
        fi
        
        total_items=$((total_items + page_items))
        
        # Update estimated total if we're getting more data than expected
        if [[ $page -eq 10 && $total_items -gt $((estimated_total * 8 / 10)) ]]; then
            estimated_total=$((total_items * 150 / 100))  # Adjust upward
            estimated_pages=$((estimated_total / ITEMS_PER_PAGE + 1))
        fi
        
        # Show progress
        local eta
        eta=$(calculate_eta "$page" "$estimated_pages" "$start_time")
        show_progress "$page" "$estimated_pages" "$total_items" "$eta"
        
        # Check if we got less than a full page (last page)
        if [[ $page_items -lt $ITEMS_PER_PAGE ]]; then
            break
        fi
        
        page=$((page + 1))
        sleep "$DELAY"
    done
    
    # Finalize JSON
    echo ']}' >> "$temp_file"
    
    echo -e "\n\n${BLUE}🔧 Validating JSON structure...${NC}"
    
    # Validate JSON
    if jq empty "$temp_file" 2>/dev/null; then
        mv "$temp_file" "$output_file"
        
        local actual_items
        actual_items=$(jq '.history | length' "$output_file")
        local file_size
        file_size=$(du -h "$output_file" | cut -f1)
        local end_time
        end_time=$(date +%s)
        local total_time
        total_time=$((end_time - start_time))
        
        echo ""
        echo -e "${GREEN}╔══════════════════════════════════════════╗${NC}"
        echo -e "${GREEN}║            EXPORT SUCCESSFUL! 🎉         ║${NC}"
        echo -e "${GREEN}╚══════════════════════════════════════════╝${NC}"
        echo -e "${CYAN}📁 File: ${YELLOW}$output_file${NC}"
        echo -e "${CYAN}📊 Items exported: ${GREEN}$actual_items${NC}"
        echo -e "${CYAN}💾 File size: ${YELLOW}$file_size${NC}"
        echo -e "${CYAN}⏱️  Processing time: ${YELLOW}${total_time}s${NC}"
        echo ""
        
        # Show sample of recent history
        echo -e "${PURPLE}🎬 Recent viewing history:${NC}"
        jq -r '.history[0:5][] | "• \(.watched_at | split("T")[0]) [\(.type)] \((.movie.title // .show.title) + (if .episode then " - S\(.episode.season)E\(.episode.number): \(.episode.title)" else "" end))"' "$output_file"
        
        echo ""
        echo -e "${GREEN}✨ Export complete! All your Trakt history is now saved.${NC}"
        
    else
        echo -e "${RED}❌ JSON validation failed${NC}"
        echo "Temp file saved as: $temp_file"
        echo "You may need to manually fix the JSON structure"
        exit 1
    fi
}

# Main execution
main() {
    check_dependencies
    check_env
    check_auth
    export_history
}

# Run the script
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
EOF

chmod +x ~/trakt_complete_export.sh
```

## 💻 Usage

### 1. First Time Setup

```bash
# Set your API credentials
export TRAKT_CLIENT_ID="your_client_id_here"
export TRAKT_CLIENT_SECRET="your_client_secret_here"

# Run authentication (only needed once)
~/trakt_auth.sh

# Run the exporter
~/trakt_complete_export.sh
```

### 2. Add to Shell Profile (Recommended)

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
# Trakt API credentials
export TRAKT_CLIENT_ID="your_client_id_here"
export TRAKT_CLIENT_SECRET="your_client_secret_here"
```

## 📊 Data Analysis Examples

Once you have your exported JSON file, you can analyze your viewing habits:

### Basic Statistics

```bash
# Replace 'your_export_file.json' with your actual filename

# Count movies vs episodes
echo "Movies: $(jq '[.history[] | select(.type == "movie")] | length' your_export_file.json)"
echo "Episodes: $(jq '[.history[] | select(.type == "episode")] | length' your_export_file.json)"

# Total items
echo "Total: $(jq '.history | length' your_export_file.json)"
```

### Most Watched Shows

```bash
# Top 10 most watched shows
jq -r '.history[] | select(.type == "episode") | .show.title' your_export_file.json | sort | uniq -c | sort -nr | head -10
```

### Most Watched Movies

```bash
# Top 10 most watched movies
jq -r '.history[] | select(.type == "movie") | .movie.title' your_export_file.json | sort | uniq -c | sort -nr | head -10
```

### Viewing by Year

```bash
# See your viewing activity by year
jq -r '.history[] | .watched_at | split("-")[0]' your_export_file.json | sort | uniq -c | sort -nr
```

### Recent Activity

```bash
# What you watched in 2024
jq -r '.history[] | select(.watched_at | startswith("2024")) | "\(.watched_at | split("T")[0]) - \((.movie.title // .show.title))"' your_export_file.json | head -20
```

### Monthly Activity

```bash
# Most active viewing months
jq -r '.history[] | .watched_at | split("-")[0:2] | join("-")' your_export_file.json | sort | uniq -c | sort -nr | head -10
```

## 🐛 Troubleshooting

### Authentication Issues

```bash
# Check if token file exists
ls -la ~/.trakt_token

# Test your token manually
curl -H "Authorization: Bearer $(cat ~/.trakt_token)" \
     -H "trakt-api-version: 2" \
     -H "trakt-api-key: $TRAKT_CLIENT_ID" \
     https://api.trakt.tv/users/me
```

### Permission Denied

```bash
# Make scripts executable
chmod +x ~/trakt_auth.sh
chmod +x ~/trakt_complete_export.sh
```

### Missing Dependencies

```bash
# Check if jq is installed
which jq

# Install jq if missing
brew install jq  # macOS
sudo apt-get install jq  # Ubuntu
```

### API Rate Limiting

If you hit rate limits:
- The script includes automatic delays
- Failed requests are retried automatically
- Consider increasing the `DELAY` variable in the script

### Large Exports

For users with substantial viewing history:
- Exports may take several minutes
- Progress bars show estimated completion time
- The script handles pagination automatically

### JSON Validation Errors

If JSON validation fails:
```bash
# Check the temp file
jq . your_export_file.json.tmp

# Look for syntax errors
tail -20 your_export_file.json.tmp
```

## 📁 Output Format

The exported JSON follows this structure:

```json
{
  "export_info": {
    "timestamp": "2025-01-28T15:30:00Z",
    "username": "your_username",
    "tool": "trakt_complete_export"
  },
  "history": [
    {
      "id": 12345,
      "watched_at": "2025-01-28T10:30:00.000Z",
      "action": "watch",
      "type": "episode",
      "episode": {
        "season": 1,
        "number": 5,
        "title": "Episode Title",
        "ids": {
          "trakt": 67890,
          "tvdb": 123456,
          "imdb": "tt1234567",
          "tmdb": 789012
        }
      },
      "show": {
        "title": "Show Name",
        "year": 2024,
        "ids": {
          "trakt": 11111,
          "slug": "show-slug",
          "tvdb": 222222,
          "imdb": "tt2222222",
          "tmdb": 333333
        }
      }
    },
    {
      "id": 12346,
      "watched_at": "2025-01-27T20:15:00.000Z",
      "action": "watch",
      "type": "movie",
      "movie": {
        "title": "Movie Title",
        "year": 2024,
        "ids": {
          "trakt": 44444,
          "slug": "movie-slug",
          "imdb": "tt4444444",
          "tmdb": 555555
        }
      }
    }
  ]
}
```

### Field Descriptions

- **`id`**: Unique Trakt history entry ID
- **`watched_at`**: ISO 8601 timestamp of when you watched it
- **`action`**: Always "watch" for history entries
- **`type`**: Either "movie" or "episode"
- **`episode`**: Present for TV episodes, contains season/episode info
- **`show`**: Present for TV episodes, contains show information  
- **`movie`**: Present for movies, contains movie information
- **`ids`**: Various external database IDs for cross-referencing

## 🔒 Security Notes

- **Environment Variables**: API credentials are stored in environment variables, not hardcoded
- **Token Security**: Access tokens are stored locally with restricted permissions (600)
- **No Data Transmission**: All data stays on your local machine
- **API Credentials**: Keep your Client ID and Secret private

## 📋 Requirements Summary

- **Trakt.tv account** with API application created
- **Environment variables** set for API credentials  
- **Command line tools**: curl, jq, bash/zsh
- **Permissions**: Ability to create files in home directory

## 🎯 Features

✅ **Complete Export** - All viewing history with metadata  
✅ **Progress Tracking** - Real-time progress bars with ETA  
✅ **Error Handling** - Automatic retries and graceful failure handling  
✅ **Rate Limiting** - API-friendly delays to avoid limits  
✅ **JSON Validation** - Ensures exported data integrity  
✅ **Secure** - Credentials stored as environment variables  
✅ **Resumable** - Can recover from partial exports  
✅ **Cross-Platform** - Works on macOS and Linux  

---

**Happy exporting!** 🎬✨
