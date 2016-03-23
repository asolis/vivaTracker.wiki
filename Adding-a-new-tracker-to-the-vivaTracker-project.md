### Overview

The process of including a new tracker into the **vivaTracker** project is very simple. Only three steps are necessary to include a tracking method into this project: 
  
1. Folder organization and cmake rules
2. Inherit and implement the Tracker Interface
3. Define the creation rules and command line options of the new implementation. 


To explain this three step process we will describe the process of including the NCC "Normalized Cross-Correlation Tracker implementation. 

Before continuing with this documentation make sure to understand the project's [folder structure]() and [guidelines](https://github.com/asolis/vivaTracker/wiki/Adding-a-new-tracker-to-the-vivaTracker-project).

### Step 1: Create your files
Inside the **trackers** folders we will create a **ncc** folder. The **vivaTracker** cmake rules will search for all folders inside the **trackers** and load the new implementation as a new dynamic library to the project. The name of the library will be defined by the folder's name. 

Our tree structure should be like this now
```
/
  trackers/
        ncc/   (<- new created folder)
        ...
   sequences/
   license/
   trackerlib/
   vivalib/
   ...
```

Inside of the "trackers/ncc" folder we will create a **CMakeList.txt** file with the following rules. This is the file the **vivaTracker** project will be looking for while searching a new tracker implementation. 

##### CMakeList.txt file content:
```CMake
GET_FILENAME_COMPONENT(CURR_DIR_NAME ${CMAKE_CURRENT_SOURCE_DIR} NAME)

FILE(GLOB files
	"*.h"
	"*.hpp"
	"*.cpp"
)

ADD_LIBRARY("${CURR_DIR_NAME}"  ${files})
```

>> Note that the new file content doesn't contain any specific details about the **ncc** name. It's an abstract template and should be used as the starting point to add any new tracker. 

Finally, we will add the headers and source code files for our implementation to the same **ncc** folder. In this example we will be using only two files: "ncc.h" and "ncc.cpp" but there is no restriction in the amount of files you could insert. 

Configure and generate the **vivaTracker** project again to include and link the new **ncc** library/tracker to the **vivaTracker** project. Details of how configure and generate the project could be found [here](https://github.com/asolis/vivaTracker/wiki/Quick-Start#CMake). 

### Step 2: Implement Your Tracker

To create a new tracker you need to inherit the Tracker interface defined in **tracker.h** and implement its 4 virtual methods. For more details about the Tracker Interface follow this [link]()

```C++
void virtual getTrackedArea(vector<Point2f> &pts) = 0;
void virtual initialize(const cv::Mat &image,
                          const cv::Rect &rect) = 0;
void virtual processFrame(const cv::Mat &image) = 0;
string virtual getDescription() { return "default";};
```

To accomplish this, we will declare our **NCCTracker** inside the **ncc.h** file. 

##### ncc.h file contents:
```C++
#ifndef __VivaTracker__ncc__
#define __VivaTracker__ncc__

//Necessary headers for implementing the new Tracker
#include "tracker.h"

//Create your new Tracker class and public inherits from Tracker 
//defined in the "tracker.h" header file
class NCCTracker :	public Tracker
{
public:
    
    //Inherited methods from the Tracker Interface
    virtual void initialize(const cv::Mat &img, const cv::Rect &rect);
    virtual void processFrame(const cv::Mat &img);
    virtual void getTrackedArea(vector<Point2f> &pts);
    virtual string getDescription();
    
private:
    // Private members of my NCCTracker implementation
    cv::Point2f p_position;
    cv::Size p_size;
    float p_window;
    cv::Mat p_template;
};


#endif
```


