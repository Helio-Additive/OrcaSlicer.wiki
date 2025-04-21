# Prerequisites

To use the Helio-integrated OrcaSlicer:

1. **Install OrcaSlicer with Helio Integration**  
   Use the installer provided by Helio Additive for your operating system.

2. **Import Supported Printer and Filament Presets**  
   - Download the preset package from Helio https://github.com/Helio-Additive/OrcaSlicer/releases/download/v2.3.0.1-rc1/250409_Helio_presets_orca_import.zip.  
   - In OrcaSlicer, go to:  
     `File >> Import >> Import Configs…`  
   - Import the presets for the printer and filament you’ll be using.
   - To run the simulation & 'Slice with Helio' you need to have selected a Helio supported printer & filament showing 'Helio' in the name of the printer and filament. 

*Troubleshooting Preset Imports:*
   - If you don't see 'Helio' in the name of the printer and filament then try re-importing the presets
   - Remember - Printer & Filament are connected - so you have to select a Helio printer to see a Helio filament
   - Close the app and reopen it
   - If this doesn't work then try importing each profile one by one
   - If this doesn't work, find the folder in which the presets are stored on your computer and manually copy the preset JSON files over.

3. **API Key Setup**  
   - COMING SOON Get your API key from the [Helio Additive Dashboard]() 
   - Or get your API key directly from Helio .  
   - Paste it into OrcaSlicer under:  
     `Settings >> Preferences >> API Key` (bottom of the panel)
