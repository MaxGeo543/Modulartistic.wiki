# Modulartistic Documentation
## Usage
* `Modulartistic.exe <generationData.json>`
where generationData.json is a .json file containing the information about the images/animations you want to create will create all such images/animations defined in it. How and what to write in such a .json file will be explained in next section. 

* `Modulartistic.exe test <generationData.json> <path to folder>`
does the same thing as the first one but generates it at the specified folder. 

* `Modulartistic.exe <midiFile.json> <timeline_template.json>`
Creates an animation for the specified midi midiFile.mid based on a given template timeline_template.json. How to write those will also be explained in next section. 

* `Modulartistic.exe <midiFile.json> <timeline_template.json> <path to folder>`
does the same thing as the last one but generates it at the specified folder. 

* `Modulartistic.exe test <timeline_template.json>`
generates tests for a timeline template defined in timeline_template.json. That means an image will be created for the base and every EventType defined in it. 



