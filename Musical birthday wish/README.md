# 🎂 Musical Birthday Wish

An interactive web application that plays the "Happy Birthday" song with synchronized animated text and visual effects. Click to start, adjust the music speed with the slider, and enjoy a personalized birthday celebration!

## Features

✨ **Interactive Musical Performance**
- Click-to-play functionality that triggers the "Happy Birthday" song
- Real-time music synthesis using the Web Audio API
- Smooth, sequential note playback with proper timing

🎯 **Animated Text Display**
- Words synchronize with musical notes
- Each word "jumps" as its corresponding note plays
- Multiple verses with different melodies for variety

⚡ **Speed Control**
- Interactive slider to adjust playback speed (0.1x to 2x)
- Dynamic speed updates without restarting the song
- Smooth acceleration/deceleration of music

🎨 **Visual Design**
- Modern dark gradient background with animated particle effects via canvas
- Responsive layout centered on the screen
- Smooth animations and transitions
- Custom-styled range input slider

## Project Structure

```
Musical birthday wish/
├── index.html      # HTML structure with canvas and text containers
├── script.js       # Web Audio API logic and event handling
├── style.css       # Styling, animations, and visual effects
└── README.md       # Project documentation
```

## How It Works

### Audio Generation (`script.js`)
- Uses the **Web Audio API** to create triangle wave oscillators
- Each note is defined with frequency (Hz), duration, and corresponding text
- The `Sound` class manages individual note playback with gain envelopes
- Notes play sequentially with exponential volume ramping

### Text Animation
- HTML spans are created for each word/syllable
- CSS `jump` animation triggers when the corresponding audio note plays
- Animation timing matches the audio duration

### Visual Effects
- Canvas element provides animated particle background (implied by canvas in HTML)
- CSS keyframes create smooth jumping effects
- Responsive design adapts to different screen sizes

## How to Use

1. **Open the file** - Launch `index.html` in a modern web browser
2. **Click to play** - Click anywhere in the wishes container to start the birthday song
3. **Adjust speed** - Use the slider at the bottom to speed up or slow down the music
4. **Enjoy** - Watch the text animate in sync with the music

## Technical Details

### Technologies Used
- **HTML5** - Semantic markup structure
- **CSS3** - Animations, gradients, and responsive design
- **JavaScript (ES6+)** - Web Audio API implementation
- **Web Audio API** - Real-time audio synthesis and processing

### Browser Support
- Chrome/Edge (full support)
- Firefox (full support)
- Safari (full support with webkit prefixes)

### Key Classes & Functions
- **`Sound` class** - Manages individual note playback, frequency, duration, and gain envelope
- **`createSpan()` function** - Creates DOM elements for each word/syllable
- **Event listeners** - Handle user interactions (click to play, slider adjustment)

## Customization

You can easily customize the birthday wish by modifying:
- **Notes array** - Change frequencies, durations, or text in `script.js`
- **Styling** - Modify colors, fonts, and animations in `style.css`
- **Canvas effects** - Add or enhance particle animations in the canvas rendering code

## Notes

- The project uses triangle waveforms for a softer, more musical tone
- Speed adjustments apply dynamically to all active and future notes
- Multiple verses with different melodies provide musical variety
- The "sister" verse shows the flexibility for personalization

## License

Free to use and modify for personal celebrations!
