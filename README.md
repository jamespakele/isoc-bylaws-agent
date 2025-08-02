# ISOC Hawaii Bylaws Q&A Telegram Bot

An n8n workflow that creates an intelligent Telegram bot to answer questions about the Internet Society Hawaii Chapter bylaws using AI.

## Overview

This workflow accepts questions from Telegram users, processes them through an AI agent with access to the complete ISOC Hawaii bylaws, and returns accurate answers. All interactions are logged for audit and compliance purposes.

## Features

- 🤖 **AI-Powered Q&A**: Uses OpenAI GPT-4o-mini with complete bylaws context
- 💬 **Telegram Integration**: Responds to messages in real-time
- 📊 **Audit Logging**: Records all Q&A pairs in Google Sheets
- 🔒 **Error Handling**: Graceful responses for unsupported messages and AI errors
- 📋 **Rich Context**: Comprehensive bylaws knowledge base for accurate answers
- ⚡ **Real-time Response**: Fast processing with markdown formatting

## Architecture

```
Telegram Message → Filter → Extract Data → AI Processing → Format Response → Send Reply
                     ↓                                            ↓
               Error Response                              Google Sheets Logging
```

### Workflow Nodes

1. **Telegram Trigger** - Receives messages from Telegram
2. **Filter Text Messages** - Only processes text messages  
3. **Extract Message Data** - Captures user info and question
4. **Prepare AI Context** - Combines question with bylaws knowledge
5. **OpenAI Chat** - Generates AI response using GPT-4o-mini
6. **Format Response** - Adds footer and formatting
7. **Send Telegram Response** - Replies to user
8. **Log to Google Sheets** - Records interaction for audit
9. **Error Handlers** - Manages unsupported messages and AI failures

## Prerequisites

- n8n instance (cloud or self-hosted)
- Telegram Bot Token
- OpenAI API Key
- Google Sheets access (OAuth2)
- Basic n8n workflow management knowledge

## Setup Instructions

### 1. Create Telegram Bot

1. Message [@BotFather](https://t.me/botfather) on Telegram
2. Send `/newbot` and follow prompts
3. Choose a name: `ISOC Hawaii Bylaws Assistant`
4. Choose a username: `isoc_hawaii_bylaws_bot` (must end in 'bot')
5. Save the Bot Token provided

### 2. Set up OpenAI API

1. Go to [OpenAI Platform](https://platform.openai.com)
2. Create account and add billing method
3. Generate API key in API Keys section
4. Save the API key securely

### 3. Create Google Sheets Document

1. Create new Google Sheets document
2. Name the first sheet "Q&A Log"
3. Add headers in row 1: `Timestamp | Username | User ID | Chat ID | Question | AI Response | Tokens Used | Model`
4. Note the document ID from the URL

### 4. Configure n8n Credentials

#### Telegram Bot Credentials
1. In n8n, go to Credentials → Add Credential
2. Select "Telegram" 
3. Name: `ISOC Hawaii Bot`
4. Access Token: [Your Bot Token]
5. Save

#### OpenAI Credentials  
1. Add Credential → "OpenAI"
2. Name: `OpenAI API`
3. API Key: [Your OpenAI API Key]
4. Save

#### Google Sheets Credentials
1. Add Credential → "Google Sheets OAuth2 API"
2. Name: `Google Sheets OAuth`
3. Follow OAuth setup process
4. Grant necessary permissions
5. Save

### 5. Set Environment Variables

In your n8n instance, set:
```
GOOGLE_SHEETS_DOCUMENT_ID=your_google_sheets_document_id
```

### 6. Import Workflow

1. In n8n, go to Workflows
2. Click "Import from File"
3. Upload `isoc-bylaws-workflow.json`
4. The workflow will import with all nodes configured

### 7. Configure Webhook (for self-hosted n8n)

1. Open the Telegram Trigger node
2. Copy the webhook URL
3. Set the webhook for your bot:
   ```bash
   curl -X POST "https://api.telegram.org/bot[BOT_TOKEN]/setWebhook" \
        -H "Content-Type: application/json" \
        -d '{"url": "[WEBHOOK_URL]"}'
   ```

### 8. Test the Workflow

1. Activate the workflow in n8n
2. Send a test message to your bot: "What is the quorum for member meetings?"
3. Verify the bot responds with accurate information
4. Check that the interaction is logged in Google Sheets

## Usage

### Starting the Bot

Users can interact with the bot by:
1. Finding your bot: `@your_bot_username`
2. Starting a chat: `/start`
3. Asking questions about ISOC Hawaii bylaws

### Example Questions

- "What is the quorum requirement for member meetings?"
- "How long do officers serve?"
- "What are the membership classes?"
- "How can a member be expelled?"
- "What are the President's duties?"
- "How are bylaw amendments approved?"

### Bot Response Format

The bot responds with:
- Direct answer based on bylaws
- Relevant context and details
- Footer with bot identification
- Markdown formatting for readability

## Configuration Options

### AI Model Settings

In the OpenAI Chat node, you can adjust:
- **Model**: `gpt-4o-mini` (recommended for cost/performance)
- **Max Tokens**: `1000` (sufficient for most answers)
- **Temperature**: `0.3` (focused, accurate responses)

### Response Customization

Modify the "Format Response" node to customize:
- Footer text
- Markdown formatting
- Additional instructions or links

### Logging Fields

The Google Sheets logging captures:
- Timestamp of interaction
- Username and User ID
- Chat ID for conversation tracking
- Original question text
- AI response content
- Token usage for cost tracking
- AI model used

## Monitoring and Maintenance

### Performance Monitoring

- Monitor token usage in Google Sheets
- Check response times in n8n execution logs
- Review error rates and failure patterns

### Cost Management

- OpenAI API costs scale with usage
- GPT-4o-mini is cost-effective for this use case
- Monitor daily/monthly API usage

### Content Updates

To update bylaws information:
1. Edit `bylaws-context.txt`
2. Update the "Prepare AI Context" node
3. Test with sample questions
4. Deploy updated workflow

## Troubleshooting

### Bot Not Responding

1. Check n8n workflow is active
2. Verify Telegram webhook is set correctly
3. Check credentials are valid
4. Review execution logs for errors

### AI Errors

1. Verify OpenAI API key is valid
2. Check API quota and billing status
3. Review error logs in n8n
4. Test with simpler questions

### Logging Issues

1. Verify Google Sheets credentials
2. Check document ID and sheet name
3. Ensure proper permissions are granted
4. Test manual Google Sheets operations

### Common Error Messages

- **"I can only help with text questions"** - User sent non-text content
- **"Error occurred during AI processing"** - OpenAI API issue
- **Workflow execution timeout** - Increase timeout in workflow settings

## Security Considerations

- Store all credentials securely in n8n
- Use environment variables for sensitive data
- Regularly rotate API keys
- Monitor for unusual usage patterns
- Limit bot access to appropriate Telegram groups

## Compliance and Audit

- All interactions logged with timestamps
- User identification preserved for accountability
- Question and response content stored
- Token usage tracked for transparency
- Supports organizational compliance requirements

## Development and Customization

### Adding New Features

1. Import workflow to n8n
2. Add new nodes between existing connections
3. Test thoroughly with sample data
4. Update documentation

### Integration Options

- Add webhook notifications for administrators
- Integrate with ticketing systems for complex queries
- Add analytics dashboards for usage insights
- Connect to document management systems

## Support

For technical issues with:
- **n8n**: Check [n8n documentation](https://docs.n8n.io)
- **Telegram Bot API**: See [Telegram Bot API docs](https://core.telegram.org/bots/api)
- **OpenAI API**: Review [OpenAI documentation](https://platform.openai.com/docs)
- **Google Sheets API**: Check [Google Sheets API docs](https://developers.google.com/sheets/api)

## License

This workflow is provided as-is for the Internet Society Hawaii Chapter. Modify as needed for your organization's requirements.

---

**Created for ISOC Hawaii Chapter**  
*Empowering members with instant access to bylaws knowledge*