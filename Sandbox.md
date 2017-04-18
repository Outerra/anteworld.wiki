# Images
![](http://wiki.outerra.com/images/thumb/a/ac/Ibd6upj4T0ETXm.jpg/800px-Ibd6upj4T0ETXm.jpg)
# Code
`
//=== Pads number values to a certain length with '0'
function pad(value, length) 
{
    return (value.toString().length < length) ? pad("0"+value, length):value;
}
`