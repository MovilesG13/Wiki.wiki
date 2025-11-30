To evaluate the performance of the application under realistic conditions, the profiling process was conducted using Flutter DevTools on a macOS environment, running the app directly on a physical iphone device. This setup allowed for more accurate insight into real-world behavior—such as frame rendering, CPU usage, memory allocation, and potential performance bottlenecks—since physical devices provide far more reliable metrics than emulators or simulators. DevTools was used to capture CPU traces, frame timings, memory snapshots, and runtime events in order to understand how the application performs during typical user interactions.

## **Performance Analysis of the Notes screen (Camera and Receipt-Capture Feature)** 

### **Before Optimizations**

Performance Analysis of the Notes screen (Camera and Receipt-Capture Feature) 
Profiling the application revealed that the feature responsible for taking photos of receipts and displaying them inside the notes screen was one of the most problematic components in terms of performance. When analyzing memory, CPU usage, and frame rendering through Flutter DevTools—running in profile mode on a physical device—several indicators consistently pointed to this functionality as a source of inefficiency and jank.


![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank1.png)
![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank2.png)
![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank3.png)


The Flutter Frames chart shows multiple frame spikes reaching 8–10 ms. A Jank occurred each time we saved a picture in the notes screen. This type of jank indicates that the UI thread was blocked performing heavy operations. In the context of the notes/receipt screen, these spikes are typically caused by:
Full-resolution image decoding
Loading large photo files from disk
Resizing or transforming bitmaps
Rendering image widgets with large textures
I repeated the action a few times and each time a picture was saved a spike was seen in the graph. 


The Memory profiling results highlight important patterns that help explain why the camera and receipt-capture feature was identified as problematic. While the overall Dart heap remains around 16 MB, the memory timeline shows repeated peaks (purple triangles) and bursts of allocation activity during interactions with the notes and camera functionality. These spikes indicate that the feature was creating short-lived but heavy objects, most likely related to image loading and processing.
![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/fotos_memoria.png)

The CPU Profiler and Flame Chart reveal that significant time is spent in functions related to rendering, painting, and layout:
FlutterView._render
_NativeParagraph_layout (expensive text layout)
_NativeCanvas_drawRect
Multiple pipeline and layer compositions
This is the typical signature of a screen that performs expensive rasterization and layout work, consistent with rendering high-resolution images in a dynamic UI. When combined with the frame spikes, it becomes clear that the camera/notes functionality placed considerable load on the UI thread.

![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/cpu.png)
![alt](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/flame.png)

## After optimization 

After implementing improvements to the Notes Screen—specifically the workflow that captures photos and stores them with user notes—the profiling results show a noticeably more efficient and responsive behavior. The primary goal of the optimization was to prevent the camera operation from blocking the UI thread, since this previously resulted in visible jank spikes, unnecessary memory churn, and longer frame render times.

![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank4.png)

![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank5.png)



In the new profiling captures, the Flutter Frames chart shows consistently low frame times (1–3 ms), with only rare and small spikes. The previously observed orange “slow frame” markers caused by camera operations no longer appear. By offloading the gallery-saving process into the background using unawaited(), the UI thread remains uninterrupted during image capture, significantly reducing the likelihood of UI freezes or jank during the interaction.
The introduction of the _saveToGalleryAsync() method moves a previously synchronous task off the main thread. Before the change, the image-saving step forced the application to wait, causing temporary stalls while the user interacted with the notes feature. Now, the UI continues instantly after the photograph is taken, while the saving operation completes in the background. This architectural change is directly reflected in the smoother profiling data.

The CPU profiling chart shows noticeably fewer long-running tasks and less rendering pressure. Since the app no longer blocks while waiting for gallery writes, the expensive image-processing functions do not accumulate on the main thread. As a result, the CPU flame chart becomes shallower and more uniform, indicating healthier distribution of workload and reduced contention on frame boundaries.

![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/memoria2.png)

The memory timeline also appears more stable. Although expected allocations still occur when images are captured, the absence of large peaks suggests that the improved flow prevents unnecessary retention of image data. The decision to compute the timestamp only once further reduces repeated allocations and micro-overhead related to metadata generation.


## **Performance Issues in the Reports Pie Chart**

The profiling results also revealed a brief but noticeable performance cost when opening the Reports screen, specifically related to the generation of the pie chart used to display the distribution of categories. Every time the user navigated to this screen, the chart widget recreated all of its visual components—including colors, layout structures, and PieChartSectionData objects—from scratch. The Memory tab shows repeated allocations for chart-related classes (such as BarChartData, PieChartSectionData, and Matrix4), which reflects the high reconstruction cost of the widget tree during initialization. In the frame timeline, this manifests as a small jank spike exactly when the Reports view is built. This behavior is expected, since the entire chart must be computed and rendered at once, but it still represents a localized performance hotspot within the app. The memory image shows that when the graph was opens and processed all the elements had to be created, we created 16 different color which explain the spikes use.

![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/jank6.png)
![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/barras.png)
![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/memoria4.png)

After optimization the memory graph showed the most changes. The spikes disappeared on the most part since the colors were initialized outside the build method. The banks in the processing analysis lowered and only appeared when first created but on a lower lever. I believe this is a normal behavior since the screen in changing completely. 

![](https://github.com/MovilesG13/Wiki/blob/main/ImagenesFlutter/memoria3.png)
