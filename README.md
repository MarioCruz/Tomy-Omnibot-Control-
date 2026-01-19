# 🤖 Robot Controller (Tomy Bots from the 80's) by Mario The Maker 

A web-based controller for DTMF-based robots (like the Tomy Omnibot). Control your robot with your keyboard, mouse, or create custom movement sequences. No soundboard app needed!

## Quick Start

1. **Open** `index.html` in your browser
2. **Connect** your computer's audio output to your robot's microphone
3. **Click** the Forward button (⬆️) - you should hear a tone
4. **Robot moves** → Success! 🎉

## Navigation Map

```
                ┌──────────────┐
                │   homepage   │
                └──────┬───────┘
                       │
     ┌─────────────────┼─────────────────┐
     ↓                 ↓                 ↓
┌─────────┐     ┌───────────┐    ┌────────────┐
│Manual   │     │Sequences  │    │Speech &    │
│Control  │     │(built-in) │    │Program     │
└────┬────┘     └─────┬─────┘    └─────┬──────┘
     │                │                │
     ├─→ D-Pad       ├─→ Square      ├─→ Speak
     ├─→ Keyboard    ├─→ Circle      ├─→ Phrases
     ├─→ Presets     ├─→ Dance       └─→ Builder
     └─→ Calibrate   └─→ (10 more)      ├─→ Create
                                         ├─→ Save
                                         └─→ Load
```

## Controls

### Manual Movement
- **Mouse/Touch**: Click direction buttons (⬆️ ⬇️ ⬅️ ➡️)
- **Keyboard**: Arrow keys or WASD

### Features

**Manual Control**
- Real-time D-Pad control
- Keyboard support (WASD/Arrows)
- Timed presets (quick 1-2 steps)
- Calibration for precision

**Calibration System**
- **Calibrate Forward Movement**: Test and adjust forward step duration
- **Calibrate Backward Movement**: Test and adjust backward step duration
- **Calibrate Left Turn**: Test and adjust 90° left rotation
- **Calibrate Right Turn**: Test and adjust 90° right rotation
- Real-time testing to fine-tune each movement
- Save calibration values for consistent sequences

**Built-in Sequences** (12 total)
- Navigation: Square, Circle, Triangle, Star, Figure-8, Zigzag
- Utilities: Patrol, Search, Spiral
- Entertainment: Dance, Moonwalk, Crazy
- **All sequences automatically use your calibrated values for perfect accuracy!**

**Speech & Programming**
- Text-to-speech with robot voice
- Quick phrase buttons (Hi, Hello, Bye, etc.)
- Visual sequence builder (drag-and-drop)
- Create, save, and load custom sequences
- **Custom sequences use your calibrated movement durations**

## Calibration Workflow

### Step 1: Calibrate Forward Movement
1. Measure a known distance (e.g., 12 inches)
2. Adjust "Forward Duration" slider
3. Click "Test Forward" button
4. Did robot move the right distance?
   - Too far? → Decrease duration
   - Too short? → Increase duration
5. Repeat until perfect

### Step 2: Calibrate Backward Movement
1. Same process as forward
2. Adjust "Backward Duration" slider
3. Click "Test Backward" button
4. Fine-tune until consistent with forward movement

### Step 3: Calibrate Turns
1. Place robot in open area
2. Adjust "Turn Duration" slider (for 90° rotation)
3. Click "Test Left 90°" button
4. Did robot turn exactly 90°?
   - Under-turned? → Increase duration
   - Over-turned? → Decrease duration
5. Click "Test Right 90°" to verify consistency
6. Repeat until both turns are precise

### Step 4: Program Sequences
Once calibrated, all your sequences will be accurate!
1. Use Sequence Builder to create patterns
2. Sequences automatically use your calibrated values
3. Built-in sequences work perfectly with your calibration
4. Save custom sequences with exact movements

## How It Works

The controller generates DTMF (phone) tones that your robot recognizes:
- **1614 Hz** = Forward
- **2013 Hz** = Backward  
- **2208 Hz** = Left Turn
- **1811 Hz** = Right Turn

These tones are sent through your speaker to the robot's microphone. The duration of each tone controls how long the movement lasts.

The robot uses DTMF (Dual-Tone Multi-Frequency) technology - the same system used by telephone keypads. Each button press generates a unique combination of tones that the robot's decoder recognizes as a specific command.

## What You Get

✅ Real-time manual control  
✅ **Complete calibration system for all movements**  
✅ 12 pre-programmed sequences (auto-calibrated)  
✅ Visual sequence builder (drag-and-drop)  
✅ **Calibrate once, use forever**  
✅ Robot speech synthesis  
✅ Keyboard support  
✅ Mobile/touch friendly  
✅ **No soundboard app needed** - everything built-in!  
✅ Open source and free

## Supported Robots

This controller works with DTMF-based robots including:
- **Tomy Omnibot** (various models)
- **Other vintage robots** that respond to DTMF signals (1980s-1990s era)
- Any robot with a microphone input and DTMF decoder

## Credits

**Inspired by**: [Kenny Storm (Scruffynorseman)](https://www.youtube.com/watch?v=q2_7oxHHZ1U&list=PLxmt8zABB71q9mBGFcQ04k3DVVC7AFYMQ) - His YouTube  on 
How To Control An Omnibot 5402 With A Phone and A Bluetooth Cassette Adapter provided the inspiration for this project.

**Philosophy**: This project takes Kenny's great ideas and makes them open source with enhanced calibration features, so you don't need an soundboard app - just your browser!

## Compatibility

- **Robots**: Any DTMF-based robot (1980s-1990s models)
- **Browsers**: Chrome, Firefox, Safari, Edge (all modern versions)
- **Audio**: Requires Bluetooth output connected to robot
- **Cost**: Free! 

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No sound from robot | Check Bluetooth, volume level, and browser speakers |
| Robot doesn't respond | Ensure robot is powered on and audio is connected |
| Movements inaccurate | Use calibration buttons to adjust forward/backward/turn durations |
| Sequences don't work right | Recalibrate all movements - calibration affects all sequences |
| Keyboard doesn't work | Click in the controller area first to give it focus |
| Robot model not responding | Verify your robot uses DTMF signals; check Kenny Storm's YouTube videos for model-specific info |

## Tips

💡 **Calibrate FIRST** - Spend 5-10 minutes calibrating before creating sequences. This is the most important step!

💡 **Test movements individually** - Use the test buttons for each movement type before running full sequences

💡 **Keep calibration values** - They're saved automatically and apply to all sequences

💡 **Try a sequence** - Once calibrated, click "Drive Square" to see perfect accuracy

💡 **Build custom patterns** - Drag movement blocks to create your own sequences using your calibrated values

💡 **Check the videos** - Kenny Storm's YouTube playlist has excellent guides for getting started with DTMF robots

## Calibration Tips

- Calibrate on the **same surface** you'll use the robot on (floor type affects movement)
- Use a **ruler or measuring tape** for accurate forward/backward calibration
- **Mark the 90° angle** on the floor with tape to verify turns
- **Test multiple times** - calibration values should be consistent
- **Recalibrate** if the robot's battery gets low or if wheel traction changes

## File

- **index.html** - Contains everything (HTML, CSS, JavaScript)

No installation, no dependencies, no soundboard app required - just open, calibrate, and use! 🚀

---

**Created for**: Vintage robot enthusiasts and makers who love retro tech

**Inspired by**: Kenny Storm (Scruffynorseman) video

**License**: Open Source - Feel free to modify and share!
