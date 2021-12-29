# Getting Started

This is Eartharium, a personal project to model different aspects of a Globe or Flat Earth in an astronomically correct way. The project can run real-time simulations, but is really intended to generate video clips for composing in a video editor (I recommend DaVinci Resolve if you don't already have a favorite). 

## Introduction to the code

The project is written in C++ and uses OpenGL for rendering. To facilitate flexible use cases, Eartharium is layer based. Various layers are rendered one on top of the other, and each layer occupies a certain portion (or all of) the screen/window.

To simply display 3D objects, all that is needed is a RenderLayer3D layer. This layer type will render a scene full of objects, as seen from the specified camera, at the specified time.

Astronomy calculations are handled by an Astronomy module, which is in charge of astronomical time keeping, and ephemeris data. In other words, it knows where everything is in space, depending on what time it is.

To tie it all together, and have a place to hold a bit of global data, an Application object is where it all starts. The Application hands out layers of different kinds, Astronomy objects and Scenes. It also assists in processing keyboard input and window resizing, as well as handling the rendering process.

## Hello Earth
The minimal setup is a single RenderLayer3D with a Scene containing a Camera and an Earth. The following example is in C++, you will be editing the Eartharium.cpp file.

I find it handy to create a function which will set up and render the scenario. Create a function somewhere above the main() function in Eartharium.cpp:

    void EarthDemo(Application* app) {
        Scene* scene = app->newScene();
        Astronomy* astro = app->newAstronomy();
        Camera* cam = scene->w_camera;
        RenderLayer3D* layer = app->newLayer3D(0.0f, 0.0f, 1.0f, 1.0f, scene, astro, cam);
        Earth* earth = scene->newEarth("NS", 180, 90);
        ...
    }

This will set up a scene, which comes with a default Camera, an Astronomy object, and tie them together in a RenderLayer3D layer. It then adds an Earth with default parameters. The "NS" is a normal sphere, a simple globe model. Earth is a mesh based on latitude and longitude, 180 is the number of facets around equator (thus 2 degrees per facet) and 90 is the facets along a meridian, pole to pole.

Even if you would want a Scene that does not change at all astronomically, you still need to provide the Astronomy object. Otherwise instantiated celestial objects or trackers will (currently) have no reasonable default values. On the upside, Astronomy calculations are only triggered when needed, it will cache values for future calls, if time has not progressed (via Astronomy::addTime() for example).

The above code is not called from anywhere, so you need to add a line 'EarthDemo(app);` to main(), to call it. The only required line in main() is the 'if (app.initWindow() == -1) return -1;` which initializes the whole system. The while(false) or while(true) section is to call Python scripts. The interface is work in progress and many functions are not yet available. You can set it to while(false) if I have been experimenting with python while I checked in the latest code, or completely remove it if you want to. Any other calls can/should also be removed from main() so it simply does the initializtion mentioned above, and calls your EarthDemo function. 

The above code will create the scenario, but will not render anything to the screen. Eartharium is meant to render animation frames, so it only generates output when you ask for it. That way you are in control of which items appear in each frame. At the ellipsis (...) add the following lines:

    ...
    app->currentEarth = earth;
    app->currentCam = cam;
    while (!glfwWindowShouldClose(app->window)) {
        app->update();
        if (app->anim) astro->addTime(0.0, 0.0, 5.0, 0.0);
        cam->update();
        app->render();
    }

The while loop will keep rendering the layer to the screen/window, otherwise it will create the scene and exit immediately. The app->update() call will process keyboard input, use ESC to quit or simply close the window.
The two lines before the while statement will let the keyboard handler know which Earth and Camera should be controlled by the keyboard. Use WASD keys to orbit Earth (this controls the Camera, Earth remains stationary.) Use SPACE to start / stop time animation (controlled by keyboard handler via `bool app->anim'.)

Earth has a number of features like latitude / longitude grids, lines of tropics / arctics etc. At the ellipsis (...) in the code above, insert the following lines at the ellipsis in the previous code snippet:

    earth->addGrid(10.0f, 0.002f, LIGHT_GREY, "LALO", false, false, false);
    earth->addPrimeMeridian(0.003f, LIGHT_RED);
    earth->addEquator(0.003f, LIGHT_RED);
    earth->addTropics();
    earth->tropicsoverlay = true;       // Overlay color is Earth::tropics
    earth->addArcticCirles();
    earth->arcticsoverlay = true;       // Overlay color is Earth::arctics
    ...

You can use addGrid() without any parameters, but the provided ones specifies the following: 10 degrees per grid line, line thickness 0.002, color light grey, add both LAtitudes and LOngitudes, degrees in radians (false), add or skip equator, add or skip prime meridian. This code skips the equator and meridian, because I chose to add those manually in a different color. Current color values are specified in the config.h file, you can add more as you please, or simply use a glm::vec4(0.8f,0.8f,0.8f,1.0f) directly, where the parameters are RGBA (A=alpha blend factor).

The addTropics() and addArcticCircles() functions will add latitude lines at the appropriate places, the overlays are colored shading of the areas. To figure out the colors, check the source code.

A powerful feature of Earth is the ability to support different geometries. All configured objects will automatically adjust to the current geometry. To change the geometry to an Azimuthal Equidistant projection (the typical Flat Earth), you could change the "NS" to "AE" in the call that creates Earth. But it is also possible to morph between two geometries. For that, simply specify the start and end geometries, for example "NSAE". Then use the M and N keys to morph between the two. Morphing is controlled by the Earth::param variable ranging from 0.0f to 1.0f. This is compared to a private Earth::m_param, to determine whether to recalculate or not. The public param can also be controlled from the GUI.

Change the mode to "NSAE" in the call to app->newEarth() and try out the morph function. Look at the Earth source code (in Earth.cpp) to see which geometries are available. To add your own geometry, you must supply a getLoc3D_ZZ() function that transforms latitude, longitude and height into Cartesian world coordinates (Earth is assumed to have a radius of 1.0f), and a getNml3D_ZZ() function that provides a surface normal. In the function names, ZZ is whatever you want your geometry to be called, for example MW for Mollweide. You then need to weave your function calls into the getLoc3D_XX() and getNml3D_XX() calls, where the switch statement pairs the 2 letter string to the function.

 