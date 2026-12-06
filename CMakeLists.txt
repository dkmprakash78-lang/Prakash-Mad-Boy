cmake_minimum_required(VERSION 3.22)

project(PrakashMadBoy VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(FetchContent)

FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
    GIT_SHALLOW TRUE
)

FetchContent_MakeAvailable(JUCE)

juce_add_plugin(PrakashMadBoy
    VERSION 1.0.0
    COMPANY_NAME "Prakash Sahu"
    BUNDLE_ID "com.prakashsahu.prakashmadboy"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT TRUE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COPY_PLUGIN_AFTER_BUILD FALSE
    VST3_AUTO_MANIFEST TRUE
    PLUGIN_MANUFACTURER_CODE PrkS
    PLUGIN_CODE PMB1
    FORMATS VST3 Standalone
    PRODUCT_NAME "Prakash-Mad-Boy"
)

juce_generate_juce_header(PrakashMadBoy)

target_sources(PrakashMadBoy
    PRIVATE
        Source/PluginProcessor.h
        Source/PluginProcessor.cpp
        Source/PluginEditor.h
        Source/PluginEditor.cpp
        Source/PercussionEngine.h
        Source/PercussionEngine.cpp
        Source/AiMidiEngine.h
        Source/AiMidiEngine.cpp
        Source/LyricsMelodyStudio.h
        Source/FormantGuideSynth.h
        Source/MidiStudioIO.h
        Source/MasterMonitor.h
)

target_compile_definitions(PrakashMadBoy
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_DISPLAY_SPLASH_SCREEN=0
)

target_link_libraries(PrakashMadBoy
    PRIVATE
        juce::juce_audio_basics
        juce::juce_audio_devices
        juce::juce_audio_formats
        juce::juce_audio_processors
        juce::juce_audio_utils
        juce::juce_core
        juce::juce_data_structures
        juce::juce_dsp
        juce::juce_events
        juce::juce_graphics
        juce::juce_gui_basics
        juce::juce_gui_extra
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_warning_flags
)
