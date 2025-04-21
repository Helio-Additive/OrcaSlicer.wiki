# FAQ

**Q: What printers and materials are supported?**  
A: Only those in the Helio presets package. We’re expanding this list frequently.

**Q: Can I export the simulation data?**  
A: Thermal index is written into the G-code for visualization. For detailed data, contact us directly.

**Q: Is there a CLI or SDK version?**  
A: Not yet, but one is planned.

**Q: What does Thermal Index mean?**  
A: It measures how close your material is to its ideal bonding temperature:  
- **0 = ideal**  
- **> 0 = too hot (risk of collapse/deformation)**  
- **< 0 = too cold (risk of delamination/warping)**

**Q: Can Helio auto-optimize my print settings?**  
A: Not yet — but we’re working on it! 

**Q: Do you simulate the actual toolpath?**  
A: Yes. The G-code is the direct input to our engine.

**Q: What’s the mesh resolution?**  
A: Finer than G-code resolution — sufficient to capture every process variation without excessive overhead.

**Q: I can't find the Helio filaments and printers in the drop down menus**  
A: Try importing each preset file one by one. If that doesn't work, copy the new preset JSON files into the local folder containing the presets that was part of the OrcaSlicer install.

