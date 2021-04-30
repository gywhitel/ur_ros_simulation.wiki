# ROS robot model
Robots are described in URDF (Unified Robot Definition Format) files in ROS.  URDF is actually a kind of `.xml` file, which looks like

```xml
<robot name="robot">
<link>	... </link>
<link>	... </link>
<joint>	... </joint>
</robot>
```

 Yet using URDF files to define robots can be quite tedious, so XACRO is introduced.