# Images
![](http://wiki.outerra.com/images/thumb/a/ac/Ibd6upj4T0ETXm.jpg/800px-Ibd6upj4T0ETXm.jpg)
# Blockquotes
>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod 
>tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At 
>vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, 
>no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit 
>amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut 
>labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam 
>et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata 
>sanctus est Lorem ipsum dolor sit amet.
# Lists

# Code Blocks
```
c++
glm::quat set_heading_pitch_roll( const double3& pos, const float3& hpr )
{
    double3 up = glm::normalize(pos);
 
    quat qu = glm::to_quat(glm::make_quat_zy_align_up(double3(0,0,1), up));
    float3 xup = qu * float3(0,1,0);

    //qu = tangential facing north

    quat qh = glm::make_quat(-hpr.x, xup) * qu;
    float3 xwest = qh * float3(-1,0,0);

    quat qp = glm::make_quat(-hpr.y, xwest) * qh;
    float3 xfwd = qp * float3(0,0,-1);

    quat qr = glm::make_quat(-hpr.z, xfwd) * qp;

    return qr;
}

```

