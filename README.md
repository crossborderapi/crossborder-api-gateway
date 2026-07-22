# CrossBorder API Gateway

Unified access to Deepseek and other Chinese LLMs via a single API endpoint.

## Features
– Single API endpoint for multiple LLMs
– DeepSeek integration (V3,R1)
– Usage tracking and rate limiting
– Developer–friendly documentation

## Quick Start
｀｀｀bash
curl –X POST https://your–api–domain.com/v1/chat/completions
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \ 
-d '{ 
"model": "deepseek-chat", 
"messages": [{"role": "user", "content": "Hello"}]
}' 

｀｀｀
## Pricing  
$0.74 per 1M tokens 

## Contact 
- Email: crossborderapi@outlook.com
- Issues: https://github.com/crossborderapi/crossborder-api-gateway/issues
## License 
MIT
