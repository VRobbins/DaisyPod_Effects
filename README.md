# Daisy Pod Development Guide
## Complete Building Blocks for Separate Repository Development

This guide provides all the essential building blocks, callbacks, and APIs you need to develop Daisy Pod effects in a completely separate repository.

---

## 📋 Table of Contents

1. [Essential Includes](#essential-includes)
2. [Hardware Initialization](#hardware-initialization)
3. [Audio Callback System](#audio-callback-system)
4. [Control System](#control-system)
5. [DSP Building Blocks](#dsp-building-blocks)
6. [Project Structure](#project-structure)
7. [Build System](#build-system)
8. [Complete Example](#complete-example)

---

## 🔧 Essential Includes

```cpp
// Core Daisy libraries
#include "daisysp.h"        // DSP library
#include "daisy_pod.h"      // Daisy Pod hardware interface

// Standard libraries
#include <math.h>           // Math functions
#include <stdint.h>         // Integer types
#include <string.h>         // String functions

// Namespaces
using namespace daisy;      // Daisy core
using namespace daisysp;    // Daisy DSP
```

---

## 🎛️ Hardware Initialization

### Basic Setup
```cpp
// Global hardware object
DaisyPod hw;

// Main initialization
int main(void)
{
    // Initialize hardware
    hw.Init();
    
    // Set audio block size (default: 4, range: 1-64)
    hw.SetAudioBlockSize(4);
    
    // Get sample rate
    float sampleRate = hw.AudioSampleRate(); // Usually 48000 Hz
    
    // Start ADC for analog controls
    hw.StartAdc();
    
    // Start audio callback
    hw.StartAudio(AudioCallback);
    
    // Main loop
    while(1) {
        // Your main loop code here
        System::Delay(6); // 6ms delay
    }
}
```

### Audio Callback Function
```cpp
void AudioCallback(AudioHandle::InterleavingInputBuffer  in,
                   AudioHandle::InterleavingOutputBuffer out,
                   size_t                                size)
{
    // Process controls (call this first)
    hw.ProcessAnalogControls();
    hw.ProcessDigitalControls();
    
    // Audio processing loop
    for(size_t i = 0; i < size; i += 2)
    {
        // Get stereo input
        float inL = in[i];
        float inR = in[i + 1];
        
        // Your DSP processing here
        float outL = inL; // Process left channel
        float outR = inR; // Process right channel
        
        // Set stereo output
        out[i] = outL;
        out[i + 1] = outR;
    }
}
```

---

## 🎮 Control System

### Available Controls

#### Analog Controls (Knobs)
```cpp
// Two potentiometers
float knob1Value = hw.knob1.Process();  // Returns 0.0 to 1.0
float knob2Value = hw.knob2.Process();  // Returns 0.0 to 1.0

// Alternative access methods
float knob1Value = hw.GetKnobValue(DaisyPod::KNOB_1);
float knob2Value = hw.GetKnobValue(DaisyPod::KNOB_2);
```

#### Digital Controls
```cpp
// Encoder
int encoderIncrement = hw.encoder.Increment();  // Returns -1, 0, or 1
bool encoderPressed = hw.encoder.Pressed();     // Returns true if pressed
bool encoderRisingEdge = hw.encoder.RisingEdge(); // True on press
bool encoderFallingEdge = hw.encoder.FallingEdge(); // True on release

// Buttons
bool button1Pressed = hw.button1.Pressed();
bool button1RisingEdge = hw.button1.RisingEdge();
bool button1FallingEdge = hw.button1.FallingEdge();

bool button2Pressed = hw.button2.Pressed();
bool button2RisingEdge = hw.button2.RisingEdge();
bool button2FallingEdge = hw.button2.FallingEdge();
```

#### LED Control
```cpp
// RGB LED control (0.0 to 1.0 for each color)
hw.led1.Set(red, green, blue);    // LED 1
hw.led2.Set(red, green, blue);    // LED 2

// Update LEDs (call after setting colors)
hw.UpdateLeds();

// Clear all LEDs
hw.ClearLeds();

// Color presets
Color c;
c.Init(Color::PresetColor::RED);
c.Init(Color::PresetColor::GREEN);
c.Init(Color::PresetColor::BLUE);
c.Init(Color::PresetColor::WHITE);
c.Init(Color::PresetColor::OFF);
hw.led1.SetColor(c);
```

---

## 🎵 DSP Building Blocks

### Core DSP Functions
```cpp
// Math functions
float sine = sinf(angle);
float cosine = cosf(angle);
float tangent = tanhf(value);  // Hyperbolic tangent (good for soft clipping)
float exponential = expf(value);
float logarithm = logf(value);
float absolute = fabsf(value);
float power = powf(base, exponent);
float square_root = sqrtf(value);

// Clamping and limiting
float clamped = DSY_CLAMP(value, min, max);
float limited = fclamp(value, min, max);

// Smoothing (exponential smoothing)
fonepole(current, target, coefficient);  // coefficient: 0.0 to 1.0

// MIDI utilities
float frequency = mtof(midi_note);  // MIDI note to frequency
float midi_note = ftom(frequency);  // Frequency to MIDI note
```

### DaisySP Modules

#### Oscillators
```cpp
Oscillator osc;
osc.Init(sampleRate);
osc.SetFreq(frequency);
osc.SetAmp(amplitude);
osc.SetWaveform(Oscillator::WAVE_SIN);
osc.SetWaveform(Oscillator::WAVE_TRI);
osc.SetWaveform(Oscillator::WAVE_SAW);
osc.SetWaveform(Oscillator::WAVE_SQUARE);
float output = osc.Process();
```

#### Filters
```cpp
// State Variable Filter (SVF)
Svf filter;
filter.Init(sampleRate);
filter.SetFreq(frequency);
filter.SetRes(resonance);
float low = filter.Low();
float high = filter.High();
float band = filter.Band();
float notch = filter.Notch();

// One Pole Filter
OnePole filter;
filter.Init(sampleRate);
filter.SetFreq(frequency);
float output = filter.Process(input);

// Tone Filter
Tone filter;
filter.Init(sampleRate);
filter.SetFreq(frequency);
float output = filter.Process(input);
```

#### Effects
```cpp
// Reverb
ReverbSc reverb;
reverb.Init(sampleRate);
reverb.SetFeedback(feedback);
reverb.SetLpFreq(lowpass_freq);
reverb.Process(inputL, inputR, &outputL, &outputR);

// Delay
DelayLine<float, MAX_SIZE> delay;
delay.Init();
delay.SetDelay(delay_time);
float read = delay.Read();
delay.Write(input);

// Chorus
Chorus chorus;
chorus.Init(sampleRate);
chorus.SetLfoFreq(lfo_freq);
chorus.SetLfoDepth(lfo_depth);
chorus.SetDelay(delay_time);
chorus.SetFeedback(feedback);
chorus.Process(input);
float left = chorus.GetLeft();
float right = chorus.GetRight();

// Phaser
Phaser phaser;
phaser.Init(sampleRate);
phaser.SetFreq(frequency);
phaser.SetLfoFreq(lfo_freq);
phaser.SetLfoDepth(lfo_depth);
phaser.SetFeedback(feedback);
phaser.SetPoles(num_poles);
float output = phaser.Process(input);

// Tremolo
Tremolo tremolo;
tremolo.Init(sampleRate);
tremolo.SetFreq(frequency);
tremolo.SetDepth(depth);
float output = tremolo.Process(input);

// Overdrive
Overdrive overdrive;
overdrive.Init();
overdrive.SetDrive(drive_amount);
float output = overdrive.Process(input);
```

#### Utility Modules
```cpp
// Parameter (for knob mapping)
Parameter param;
param.Init(knob, min_value, max_value, curve);
float value = param.Process();

// DC Blocker
DcBlock dcblock;
dcblock.Init(sampleRate);
float output = dcblock.Process(input);

// Metro (clock generator)
Metro metro;
metro.Init(frequency, sampleRate);
bool triggered = metro.Process();

// Sample and Hold
SampleHold sh;
sh.Init();
sh.SetTrig(trigger);
float output = sh.Process(input);
```

---

## 📁 Project Structure

### Recommended Directory Structure
```
YourProject/
├── src/
│   ├── main.cpp              # Main application
│   ├── audio_callback.cpp    # Audio processing
│   └── controls.cpp          # Control handling
├── include/
│   └── your_effect.h         # Effect class definitions
├── lib/
│   ├── libDaisy/             # Daisy core library
│   └── DaisySP/              # Daisy DSP library
├── Makefile                  # Build configuration
└── README.md                 # Project documentation
```

### Makefile Template
```makefile
# Project Name
TARGET = YourEffect

# Sources
CPP_SOURCES = src/main.cpp src/audio_callback.cpp src/controls.cpp

# Library Locations
LIBDAISY_DIR = lib/libDaisy
DAISYSP_DIR = lib/DaisySP

# Core location, and generic Makefile.
SYSTEM_FILES_DIR = $(LIBDAISY_DIR)/core
include $(SYSTEM_FILES_DIR)/Makefile
```

---

## 🔨 Build System

### Prerequisites
- ARM GCC toolchain
- Make
- Git

### Building
```bash
# Clone dependencies
git clone https://github.com/electro-smith/libDaisy.git lib/libDaisy
git clone https://github.com/electro-smith/DaisySP.git lib/DaisySP

# Build libraries
cd lib/libDaisy && make
cd ../DaisySP && make

# Build your project
cd ../../ && make
```

---

## 🎯 Complete Example

### Basic Effect Template
```cpp
#include "daisysp.h"
#include "daisy_pod.h"

using namespace daisy;
using namespace daisysp;

DaisyPod hw;

// Effect parameters
float dryWet = 0.5f;
float effectParam1 = 0.0f;
float effectParam2 = 0.0f;

// Effect state variables
float lastInput = 0.0f;
float lastOutput = 0.0f;

void AudioCallback(AudioHandle::InterleavingInputBuffer  in,
                   AudioHandle::InterleavingOutputBuffer out,
                   size_t                                size)
{
    // Process controls
    hw.ProcessAnalogControls();
    hw.ProcessDigitalControls();
    
    // Update parameters from knobs
    dryWet = hw.knob1.Process();
    effectParam1 = hw.knob2.Process();
    
    // Audio processing
    for(size_t i = 0; i < size; i += 2)
    {
        float inL = in[i];
        float inR = in[i + 1];
        
        // Your effect processing here
        float processedL = inL * (1.0f + effectParam1);
        float processedR = inR * (1.0f + effectParam1);
        
        // Mix dry and wet
        float outL = inL * (1.0f - dryWet) + processedL * dryWet;
        float outR = inR * (1.0f - dryWet) + processedR * dryWet;
        
        out[i] = outL;
        out[i + 1] = outR;
    }
}

int main(void)
{
    // Initialize hardware
    hw.Init();
    hw.SetAudioBlockSize(4);
    
    // Initialize parameters
    dryWet = 0.5f;
    effectParam1 = 0.0f;
    effectParam2 = 0.0f;
    
    // Start audio
    hw.StartAdc();
    hw.StartAudio(AudioCallback);
    
    // Main loop
    while(1)
    {
        // Update LED based on effect state
        hw.led1.Set(dryWet, effectParam1, 0.0f);
        hw.UpdateLeds();
        
        System::Delay(6);
    }
}
```

---

## 📚 Additional Resources

### DaisySP Module Categories
- **Control**: ADSR, Envelopes, Phasors
- **Drums**: Bass drums, snares, hi-hats
- **Dynamics**: Compressors, limiters, crossfades
- **Effects**: Reverb, delay, chorus, phaser, etc.
- **Filters**: SVF, one-pole, ladder, etc.
- **Noise**: White noise, dust, particles
- **Physical Modeling**: Karplus-Strong, resonators
- **Sampling**: Granular synthesis
- **Synthesis**: Oscillators, FM, formants
- **Utility**: Math functions, DC blockers, etc.

### Important Constants
```cpp
// Sample rates
#define SAMPLE_RATE 48000.0f
#define SAMPLE_RATE_48K 48000.0f

// Math constants
#define PI 3.14159265359f
#define TWO_PI 6.28318530718f

// Audio constants
#define MAX_DELAY static_cast<size_t>(48000 * 2.5f)  // 2.5 seconds
```

### Memory Management
```cpp
// Use SDRAM for large buffers
float largeBuffer[8192] DSY_SDRAM_BSS;

// Use DMA for LED drivers
static LedDriverPca9685<2, true>::DmaBuffer DMA_BUFFER_MEM_SECTION
    led_dma_buffer_a, led_dma_buffer_b;
```

---

## 🚀 Tips for Development

1. **Always call `ProcessAnalogControls()` and `ProcessDigitalControls()` in your audio callback**
2. **Use `System::Delay(6)` in your main loop for proper timing**
3. **Initialize all DSP modules with the correct sample rate**
4. **Use `DSY_CLAMP()` or `fclamp()` to limit parameter ranges**
5. **Use `fonepole()` for smooth parameter changes**
6. **Test with different audio block sizes (1-64)**
7. **Use SDRAM for large delay lines and buffers**
8. **Keep audio processing deterministic (no random calls in audio callback)**

This guide provides all the essential building blocks you need to develop Daisy Pod effects in a separate repository! 🎸

