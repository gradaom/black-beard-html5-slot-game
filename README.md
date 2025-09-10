# SLOT BLACK BEARD - Free Play Version

🏴‍☠️ A pirate-themed HTML5 slot machine game converted to free play mode.

## Changes Made

### ✅ Authentication Removed
- Removed Google OAuth authentication system
- Deleted `auth.js`, `userpage.html`, and `userpage.js` files
- Modified `index.html` to go directly to the game

### ✅ Free Play Configuration
- **Starting Credits**: Increased from 1 to 1000 virtual credits
- **Slot Cash Pool**: Increased from 10,000 to 50,000 for more generous payouts
- **Win Rate**: Increased from 35% to 45% for better player experience
- **Free Spin Rate**: Increased from 10% to 15%
- **Bonus Rate**: Increased from 10% to 15%
- **Coin Values**: Updated to [1, 2, 5, 10, 15, 20, 25, 30, 40, 50] for better gameplay

### ✅ Offline Mode
- Removed all server API calls to `mines.cloudapi.stream`
- Game now runs completely offline
- No user registration or login required
- Credits reset to 1000 when "recharge" is triggered

### ✅ Enhanced Features
- Credits button enabled for easy balance viewing
- Return to main page instead of user dashboard
- Local score logging instead of server saving

## How to Play

1. Open `index.html` in your browser
2. Click "START PLAYING" to begin
3. Enjoy the pirate-themed slot machine with 1000 virtual credits
4. Use the "Credits" button to view your balance
5. When credits run low, the game will offer to reset to 1000 credits

## Game Features

- **20 Paylines**: Multiple ways to win
- **Free Spins**: Triggered by 3+ free spin symbols
- **Bonus Game**: Interactive pirate ship battle with cannon firing
- **High-Quality Graphics**: Pirate-themed symbols and animations
- **Sound Effects**: Immersive audio experience
- **Mobile Friendly**: Responsive design with orientation detection

## Technical Details

- Built with HTML5 Canvas and CreateJS
- Audio powered by Howler.js
- Bootstrap for UI components
- No external dependencies for core gameplay
- Fully self-contained and portable

Enjoy your free pirate slot adventure! 🎰⚓
