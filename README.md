# TypeRush - Advanced Typing Test

An engaging typing speed test application with real-time WPM tracking, multi-language support, and comprehensive statistics.

## Features

- **Multi-language Support**: English, Bangla, Arabic, and Hindi
- **Real-time Metrics**: Track WPM, accuracy, and character streaks
- **Customizable Tests**: Choose duration (30s, 60s, 120s) and font preferences
- **Sound Effects**: Audio feedback for keystrokes and word completion
- **Leaderboard**: Save and view your best performances
- **Theme Options**: Cyberpunk, light, and dark modes
- **Performance Monitoring**: Integrated with Vercel Speed Insights

## Vercel Speed Insights

This project includes Vercel Speed Insights for monitoring Core Web Vitals and performance metrics.

### Setup

Speed Insights is already configured in this project. When deployed to Vercel:

1. Enable Speed Insights in your Vercel project dashboard
2. Navigate to Speed Insights from the sidebar
3. Click "Enable" for your project
4. Deploy the application

The tracking script will automatically load from `/_vercel/speed-insights/script.js` when deployed.

### Local Development

Speed Insights does not track data in development mode. Metrics will only be collected when the application is deployed to production on Vercel.

## Deployment

This project is configured for deployment on Vercel:

```bash
# Install dependencies
npm install

# Deploy to Vercel
vercel deploy
```

The `vercel.json` configuration ensures proper routing for the single-page application.

## License

ISC
