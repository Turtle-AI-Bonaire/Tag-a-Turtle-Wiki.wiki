<html><head></head><body><h1>Tag-a-Turtle: AI-Powered Turtle Recognition System Project Plan</h1>
<h2>Overview</h2>
<p>The Tag-a-Turtle project is an AI-powered turtle recognition system developed in partnership with Bonaire Turtles. Our goal is to create a reliable tool that helps researchers identify and track individual turtles from facial photographs without disturbing them in their natural habitat.</p>
<p>This is the project plan for the 2425vj semester - Spring 2025.</p>
<h2>Problem Statement</h2>
<p>Current turtle identification methods face significant challenges:</p>
<ul>
<li>Existing LightGlue-based system achieves only 50% accuracy in field conditions (despite 92% claimed accuracy in controlled environments)</li>
<li>Limited ability to process underwater photographs</li>
<li>Poor adaptation to changes in turtle appearance over time (scars, algae growth)</li>
<li>Sensitive to image quality and orientation issues</li>
</ul>
<h2>Project Goals</h2>
<h3>Primary Objectives</h3>
<ul>
<li>Enable recognition of turtles from underwater photos to minimize habitat disturbance</li>
<li>Improve identification accuracy to 80-90% (from top 5 matches)</li>
<li>Maintain ease-of-use for field researchers</li>
<li>Process images within 8 hours for next-day availability</li>
</ul>
<h3>Accuracy Targets</h3>
<ul>
<li><strong>Must Have</strong>: 70% accuracy minimum (top 5 matches)</li>
<li><strong>Should Have</strong>: 85% accuracy or higher</li>
<li><strong>Could Have</strong>: 95%+ accuracy (near-perfect, matching physical tags)</li>
</ul>
<h2>Team Members</h2>

Name | Role | Specialization | Contact
-- | -- | -- | --
Daniil Rayu | Student (3rd Semester) | Software, AI | d.rayu@student.fontys.nl
Dewi Berkhof | Student (7th Semester) | Media, Software | d.berkhof@student.fontys.nl
Andrada Pancu | Student (6th Semester) | Technology, Software | a.pancu@student.fontys.nl
Kaan Seçen | Student (4th Semester) | Software | k.secen@student.fontys.nl
Yasmin Kfuri | Student (4th Semester) | Software | y.abhraokfuri@student.fontys.nl


<h2>Technical Requirements</h2>
<h3>Must Have</h3>
<ul>
<li><strong>Google Colab Compatibility</strong>: System must function within Google Colab environment</li>
<li><strong>Processing Time</strong>: Maximum 8 hours per image processing job</li>
<li><strong>File Format</strong>: JPG file compatibility</li>
<li><strong>Underwater Support</strong>: Must work with underwater turtle photographs</li>
<li><strong>Minimum Accuracy</strong>: 70% accuracy from top 5 image matches</li>
</ul>
<h3>Should Have</h3>
<ul>
<li><strong>Enhanced Accuracy</strong>: 85% or higher accuracy rate</li>
<li><strong>Auto-Database Updates</strong>: Automatic addition of new images to the system</li>
<li><strong>Faster Processing</strong>: Under 2 hours processing time</li>
</ul>
<h3>Could Have</h3>
<ul>
<li><strong>Historical Data Display</strong>: Show historical data for identified turtles</li>
<li><strong>Web Application</strong>: Replace Google Notebook with user-friendly web interface</li>
<li><strong>Near-Perfect Accuracy</strong>: 95%+ accuracy to potentially replace physical tagging</li>
</ul>
<h2>Development Phases</h2>
<h3>Phase 1: Research &amp; Setup (Sprint 1)</h3>
<p><strong>Timeline</strong>: Mar 10th - Mar 28th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Set up modular inference and training pipelines</li>
<li>Create comprehensive dataset for model training</li>
<li>Research alternative models and preprocessing techniques</li>
<li>Investigate fine-tuning approaches</li>
</ul>
<p><strong>Deliverables</strong>:</p>
<ul>
<li>Combined dataset ready for training and testing</li>
<li>List of supplementary datasets</li>
<li>Existing model for preprocessing tests</li>
</ul>
<h3>Phase 2: Iterative Development (Sprints 2-3)</h3>
<p><strong>Timeline</strong>: Mar 31st - May 16th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Select optimal recognition model through testing</li>
<li>Optimize preprocessing methods</li>
<li>Determine best fine-tuning configuration</li>
<li>Achieve 50% recognition accuracy milestone</li>
</ul>
<p><strong>Key Focus Areas</strong>:</p>
<ul>
<li>Model selection and comparison</li>
<li>Hyperparameter tuning</li>
<li>Dataset optimization for fine-tuning</li>
</ul>
<h3>Phase 3: Integration &amp; Deployment (Sprints 4-5)</h3>
<p><strong>Timeline</strong>: May 19th - June 28th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Optimize workflow and accuracy</li>
<li>Deploy system in Google Colab</li>
<li>Create comprehensive user documentation</li>
<li>Conduct field testing with stakeholders</li>
<li>Achieve 70% minimum accuracy target</li>
</ul>
<p><strong>Final Deliverables</strong>:</p>
<ul>
<li>Functional Google Colab notebook</li>
<li>User documentation and instructions</li>
<li>Field-tested system with stakeholder feedback</li>
</ul>
<h2>Previous System Analysis</h2>
<p>The previous turtle recognition system used:</p>
<ol>
<li><strong>YOLOv8</strong> for turtle head detection</li>
<li><strong>Segment Anything Model (SAM)</strong> for background removal</li>
<li><strong>EfficientNet-B0</strong> for face alignment</li>
<li><strong>LightGlue</strong> for feature extraction and matching</li>
</ol>
<p><strong>Performance Issues Identified</strong>:</p>
<ul>
<li>LightGlue not fine-tuned for turtle-specific features</li>
<li>Small training dataset limiting generalization</li>
<li>Poor handling of underwater images</li>
<li>Inability to adapt to turtle appearance changes over time</li>
<li>High sensitivity to image quality and orientation</li>
</ul>
<h2>User Stories</h2>
<ul>
<li><strong>Stakeholder</strong>: "I want a reliable performance indicator to understand progress relative to previous versions"</li>
<li><strong>Field Researcher</strong>: "I want an easy-to-use UI that any employee can operate with minimal training"</li>
<li><strong>Conservation Team</strong>: "I want 70%+ accuracy to reduce reliance on physical tags and DNA tests"</li>
<li><strong>Developer</strong>: "I want sub-10-minute execution time for rapid model testing"</li>
<li><strong>Research Team</strong>: "I want the model trained on diverse datasets for robust performance in varied conditions"</li>
</ul>
<h2>Risk Management</h2>
<h3>High-Risk Items</h3>
<ul>
<li>Model processing time exceeding limits</li>
<li>Accuracy targets not being met despite optimization efforts</li>
<li>Limited availability of supplementary training datasets</li>
</ul>
<h3>Mitigation Strategies</h3>
<ul>
<li>Use smaller datasets and images for testing iterations</li>
<li>Implement model quantization and optimization techniques</li>
<li>Engage expert consultation early when issues arise</li>
<li>Focus on robust validation tools for component testing</li>
</ul>
<h2>Getting Started</h2>
<ol>
<li><strong>Environment Setup</strong>: Ensure Google Colab access and required permissions</li>
<li><strong>Data Preparation</strong>: Gather and organize turtle photograph datasets</li>
<li><strong>Pipeline Setup</strong>: Initialize training and inference pipelines</li>
<li><strong>Model Training</strong>: Begin with research phase objectives</li>
<li><strong>Testing</strong>: Validate performance against accuracy targets</li>
</ol>
<h2>Documentation &amp; Resources</h2>
<ul>
<li>Project Notion board contains detailed task deadlines</li>
<li>Comprehensive documentation provided for system maintenance</li>
<li>Expert consultation available throughout development phases</li>
</ul>
<h2>Future Enhancements</h2>
<ul>
<li>Web application development for improved user experience</li>
<li>Historical data tracking and analysis features</li>
<li>Integration with existing turtle conservation databases</li>
<li>Potential expansion to other marine life recognition tasks</li>
</ul>
<hr>
<p><em>This project is developed in collaboration with Bonaire Turtles as part of ongoing sea turtle conservation efforts.</em></p></body></html><html><head></head><body><h1>Tag-a-Turtle: AI-Powered Turtle Recognition System</h1>
<h2>Overview</h2>
<p>The Tag-a-Turtle project is an AI-powered turtle recognition system developed in partnership with Bonaire Turtles. Our goal is to create a reliable tool that helps researchers identify and track individual turtles from facial photographs without disturbing them in their natural habitat.</p>
<h2>Problem Statement</h2>
<p>Current turtle identification methods face significant challenges:</p>
<ul>
<li>Existing LightGlue-based system achieves only 50% accuracy in field conditions (despite 92% claimed accuracy in controlled environments)</li>
<li>Limited ability to process underwater photographs</li>
<li>Poor adaptation to changes in turtle appearance over time (scars, algae growth)</li>
<li>Sensitive to image quality and orientation issues</li>
</ul>
<h2>Project Goals</h2>
<h3>Primary Objectives</h3>
<ul>
<li>Enable recognition of turtles from underwater photos to minimize habitat disturbance</li>
<li>Improve identification accuracy to 80-90% (from top 5 matches)</li>
<li>Maintain ease-of-use for field researchers</li>
<li>Process images within 8 hours for next-day availability</li>
</ul>
<h3>Accuracy Targets</h3>
<ul>
<li><strong>Must Have</strong>: 70% accuracy minimum (top 5 matches)</li>
<li><strong>Should Have</strong>: 85% accuracy or higher</li>
<li><strong>Could Have</strong>: 95%+ accuracy (near-perfect, matching physical tags)</li>
</ul>
<h2>Team Members</h2>

Name | Role | Specialization | Contact
-- | -- | -- | --
Daniil Rayu | Student (3rd Semester) | Software, AI | d.rayu@student.fontys.nl
Dewi Berkhof | Student (7th Semester) | Media, Software | d.berkhof@student.fontys.nl
Andrada Pancu | Student (6th Semester) | Technology, Software | a.pancu@student.fontys.nl
Kaan Seçen | Student (4th Semester) | Software | k.secen@student.fontys.nl
Yasmin Kfuri | Student (4th Semester) | Software | y.abhraokfuri@student.fontys.nl


<h2>Technical Requirements</h2>
<h3>Must Have</h3>
<ul>
<li><strong>Google Colab Compatibility</strong>: System must function within Google Colab environment</li>
<li><strong>Processing Time</strong>: Maximum 8 hours per image processing job</li>
<li><strong>File Format</strong>: JPG file compatibility</li>
<li><strong>Underwater Support</strong>: Must work with underwater turtle photographs</li>
<li><strong>Minimum Accuracy</strong>: 70% accuracy from top 5 image matches</li>
</ul>
<h3>Should Have</h3>
<ul>
<li><strong>Enhanced Accuracy</strong>: 85% or higher accuracy rate</li>
<li><strong>Auto-Database Updates</strong>: Automatic addition of new images to the system</li>
<li><strong>Faster Processing</strong>: Under 2 hours processing time</li>
</ul>
<h3>Could Have</h3>
<ul>
<li><strong>Historical Data Display</strong>: Show historical data for identified turtles</li>
<li><strong>Web Application</strong>: Replace Google Notebook with user-friendly web interface</li>
<li><strong>Near-Perfect Accuracy</strong>: 95%+ accuracy to potentially replace physical tagging</li>
</ul>
<h2>Development Phases</h2>
<h3>Phase 1: Research &amp; Setup (Sprint 1)</h3>
<p><strong>Timeline</strong>: Mar 10th - Mar 28th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Set up modular inference and training pipelines</li>
<li>Create comprehensive dataset for model training</li>
<li>Research alternative models and preprocessing techniques</li>
<li>Investigate fine-tuning approaches</li>
</ul>
<p><strong>Deliverables</strong>:</p>
<ul>
<li>Combined dataset ready for training and testing</li>
<li>List of supplementary datasets</li>
<li>Existing model for preprocessing tests</li>
</ul>
<h3>Phase 2: Iterative Development (Sprints 2-3)</h3>
<p><strong>Timeline</strong>: Mar 31st - May 16th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Select optimal recognition model through testing</li>
<li>Optimize preprocessing methods</li>
<li>Determine best fine-tuning configuration</li>
<li>Achieve 50% recognition accuracy milestone</li>
</ul>
<p><strong>Key Focus Areas</strong>:</p>
<ul>
<li>Model selection and comparison</li>
<li>Hyperparameter tuning</li>
<li>Dataset optimization for fine-tuning</li>
</ul>
<h3>Phase 3: Integration &amp; Deployment (Sprints 4-5)</h3>
<p><strong>Timeline</strong>: May 19th - June 28th</p>
<p><strong>Goals</strong>:</p>
<ul>
<li>Optimize workflow and accuracy</li>
<li>Deploy system in Google Colab</li>
<li>Create comprehensive user documentation</li>
<li>Conduct field testing with stakeholders</li>
<li>Achieve 70% minimum accuracy target</li>
</ul>
<p><strong>Final Deliverables</strong>:</p>
<ul>
<li>Functional Google Colab notebook</li>
<li>User documentation and instructions</li>
<li>Field-tested system with stakeholder feedback</li>
</ul>
<h2>Previous System Analysis</h2>
<p>The previous turtle recognition system used:</p>
<ol>
<li><strong>YOLOv8</strong> for turtle head detection</li>
<li><strong>Segment Anything Model (SAM)</strong> for background removal</li>
<li><strong>EfficientNet-B0</strong> for face alignment</li>
<li><strong>LightGlue</strong> for feature extraction and matching</li>
</ol>
<p><strong>Performance Issues Identified</strong>:</p>
<ul>
<li>LightGlue not fine-tuned for turtle-specific features</li>
<li>Small training dataset limiting generalization</li>
<li>Poor handling of underwater images</li>
<li>Inability to adapt to turtle appearance changes over time</li>
<li>High sensitivity to image quality and orientation</li>
</ul>
<h2>User Stories</h2>
<ul>
<li><strong>Stakeholder</strong>: "I want a reliable performance indicator to understand progress relative to previous versions"</li>
<li><strong>Field Researcher</strong>: "I want an easy-to-use UI that any employee can operate with minimal training"</li>
<li><strong>Conservation Team</strong>: "I want 70%+ accuracy to reduce reliance on physical tags and DNA tests"</li>
<li><strong>Developer</strong>: "I want sub-10-minute execution time for rapid model testing"</li>
<li><strong>Research Team</strong>: "I want the model trained on diverse datasets for robust performance in varied conditions"</li>
</ul>
<h2>Risk Management</h2>
<h3>High-Risk Items</h3>
<ul>
<li>Model processing time exceeding limits</li>
<li>Accuracy targets not being met despite optimization efforts</li>
<li>Limited availability of supplementary training datasets</li>
</ul>
<h3>Mitigation Strategies</h3>
<ul>
<li>Use smaller datasets and images for testing iterations</li>
<li>Implement model quantization and optimization techniques</li>
<li>Engage expert consultation early when issues arise</li>
<li>Focus on robust validation tools for component testing</li>
</ul>
<h2>Getting Started</h2>
<ol>
<li><strong>Environment Setup</strong>: Ensure Google Colab access and required permissions</li>
<li><strong>Data Preparation</strong>: Gather and organize turtle photograph datasets</li>
<li><strong>Pipeline Setup</strong>: Initialize training and inference pipelines</li>
<li><strong>Model Training</strong>: Begin with research phase objectives</li>
<li><strong>Testing</strong>: Validate performance against accuracy targets</li>
</ol>
<h2>Documentation &amp; Resources</h2>
<ul>
<li>Project Notion board contains detailed task deadlines</li>
<li>Comprehensive documentation provided for system maintenance</li>
<li>Expert consultation available throughout development phases</li>
</ul>
<h2>Future Enhancements</h2>
<ul>
<li>Web application development for improved user experience</li>
<li>Historical data tracking and analysis features</li>
<li>Integration with existing turtle conservation databases</li>
<li>Potential expansion to other marine life recognition tasks</li>
</ul>
<hr>
<p><em>This project is developed in collaboration with Bonaire Turtles as part of ongoing sea turtle conservation efforts.</em></p></body></html>