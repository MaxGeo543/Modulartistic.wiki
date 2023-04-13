# 1. Command Line Usage
* `Modulartistic.exe <generationData.json>`
where generationData.json is a .json file containing the information about the images/animations you want to create will create all such images/animations defined in it. How and what to write in such a .json file will be explained in next section. 

* `Modulartistic.exe test <generationData.json> <path to folder>`
does the same thing as the first one but generates it at the specified folder. 

* `Modulartistic.exe <midiFile.mid> <timeline_template.json>`
Creates an animation for the specified midi midiFile.mid based on a given template timeline_template.json. How to write those will also be explained in next section. 

* `Modulartistic.exe <midiFile.mid> <timeline_template.json> <path to folder>`
does the same thing as the last one but generates it at the specified folder. 

* `Modulartistic.exe test <timeline_template.json>`
generates tests for a timeline template defined in timeline_template.json. That means an image will be created for the base and every EventType defined in it. 


# 2. Structure of generationData.json
GenerationData used to generate images and animations is stored in .json files. The application comes with some demo files and more can be found in the repository. The .json files should follow a simple list structure:
```
[
  FirstObject,
  SecondObject,
  ...,
  LastObject
]
```
where the objects are either of type GenerationArgs, State, StateSequence or StateTimeline. Snippets for each of these will be shown in the following chapters or can be found in the repository. 

I intend to make a user interface for it to replace all the json editing eventually but it's not a priority right now since
1. I have little experience with GUI programming and
2. It already _does_ work (it's just complex...)

## 2.1 GenerationArgs json snippet
```
  {
    "Function": "x*y",
    "Size": [ 500, 500 ],
    "Framerate": 12,
    "AddOns": []
  }
```
## 2.2 State json snippet
```
  {
    "Name": "State",
    "Mod": 500,
    "ModLimLow": 0,
    "ModLimUp": 500,
    "X0": 0,
    "Y0": 0,
    "XZoom": 1,
    "YZoom": 1,
    "Rotation": 0,
    "ColorMinimum": 0,
    "ColorSaturation": 1,
    "ColorValue": 1,
    "ColorAlpha": 1,
    "InvalidColor": [ 0, 0, 0, 0 ],
    "ColorFactors": [ 1, 1, 1 ],
    "Parameters": [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
  }
```

## 2.3 Scene & StateSequence json snippets
### 2.3.1 Scene json snippet
Replace \<State\> with an actual State json
```
      {
        "State": <State>,
        "Length": 3,
        "EasingType": "Linear"
      }
```

### 2.3.2 StateSequence json snippet
Replace \<FirstScene\>, ..., \<LastScene\> with actual scene jsons (how many you want)
```
  {
    "Name": "StateSequence",
    "Scenes": [ <FirstScene>, ..., <LastScene> ]
  }
```

## 2.4 StateEvent & StateTimeline json snippets
### 2.4.1 StateEvent json snippet
Replace \<State1\> and \<State2\> with actual State jsons. (**Without Name Property!!** Not all properties have to be defined either since the States here define a change. For properties without values there will simply be no change.)
```
      {
        "StartTime": 0,
        "Length": 0,
        "AttackTime": 0,
        "AttackEasingType": "Linear",
        "DecayTime": 0,
        "DecayEasingType": "Linear",
        "ReleaseTime": 0,
        "ReleaseEasingType": "Linear",
        "PeakValues": <State1>,
        "SustainValues": <State2>
      }
```

### 2.4.2 StateTimeline json snippet
Replace \<FirstStateEvent\>, ..., \<LastStateEvent\> with actual StateEvent jsons (how many you want)

and replace \<BaseState\> with an actual state json. 
```
  {
    "Name": "StateTimeline",
    "Length": 5000,
    "Base": <BaseState>,
    "Events": [
      <FirstStateEvent>,
      ...,
      <LastStateEvent>
    ]
  }
```

## Examples
