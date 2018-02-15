# Introduction to Interfaces in Typescript
Interfaces are synonymous to contracts. Contracts declare terms that parties should abide by, Interfaces *declare* variables and methods that classes implementing it must *define*. Note the use of *declare* with interfaces as variables cannot be instantiated and methods cannot be defined within an interface and typescript will always raise an error when you attempt to. Interfaces are declared using the keyword `interface`. Below is an example interface called rectangleOptions;
```
interface RectangleOptions {
    // Variable declarations
    width: number;
    length: number;
    height?: number;

    // Method declarations
    getWidth(): number;
    getLength(): number;
    getHeight?(): number;
}
```
It's compulsory for classes that implement an interface to instantiate or redeclare all it's variables and define all it's methods except those declared with `?` before the colon such as height and getHeight. The `?` is used to declare optional variables and methods.

Interface properties can also be made readonly such that their value is only modifiable when the object is first created by prepending `readonly` to their declaration. This is similar to how `const` works with the only difference being that `const` is meant for variables while `readonly` is meant for properties. For example;
```
interface Location {
    readonly x: number;
    readonly y: number;
}
let location1: Location = {x: 2, y: 3}
location1.x = 6 // This will raise an error
```

Classes use the keyword `implements` to implement an interface. For example, the class TwoDRectangleOptions below implements the RectangleOptions interface.
```
class TwoDRectangleOptions implements RectangleOptions {
    width: number;
    length: number;

    getWidth = ()=> {
        return this.width;
    }

    getLength = ()=> {
        return this.length;
    }
}
```
## Use case
Consider the below function that takes in an object having rectangle options and draws a 2D or 3D rectangle accordingly.
```
function drawRectangle(options: rectangleOptions) {
    const width = options.width;
    const length = options.length;
    if(options.height != null){
        const height = options.height;
        
        // logic to draw 3D rectangle goes here
        return
    }

    // logic to Draw 2D Rectangle goes here

}
```
The object MUST have _width_ and _length_ attributes and optionally _height_ for the function properly. We should write an interface (contract) rectangleOptions to enforce this.
```
interface rectangleOptions {
    width: number;
    length: number;
    height?: number;
}
```
If we try to call the function with objects that violates the contract, typescript will flag it to us as below;

Invalid attribute
![Invalid attribute](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/invalid%20attribute.png?attachauth=ANoY7cpZHboLcacM-bqKVj4l6HJCIzzHDZybfHRGbX_o6v-G_t1uaEzQo5IQH-OVgCxIUeCxYXm7gyK1Xj-FdG90eYRXPTRvS02aneY1GEj53vpQ3_y0qYu4HqnyafVK8YEEAUudVFraG9kagC3L4w-U_i8DNcI8CMDfHVU6nTSIcCpUZrFQTnBc2dwfxKUHAoM73mgCx0voan-8cFLhQCtKzEGKzNgvNRUIPRaXLqX9fqk_2RjG01A6aYdhmWHAJxCo4tFGaZrZ&attredirects=0)

Missing required attribute
![missing required attribute 1](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/missing%20required%20attribute%201.png?attachauth=ANoY7co0Ty5F62LYFilogkZY8CiAh-20uJ1dkecpaJqmp1XMUa5orCKNdKZQqqKaxznV3s27PCpjPbjOronAM_NkKy5xV1Y4X1v-9BcahEWgw5Mv9xyIEB6VDZdhv9AtTtT88_wgivrw_kA7ur8ruVLS2cZ_UDcmYRKInEZA-bwZm3Ziuq9OBKO42CMf5vE-k0yoGsUzMGq0FYaaFHllVQRNY-Fz6iqVwDaw384uE3PBEuAyglqLnjoFou5wY3fZshT9A4e-JYIV&attredirects=0)

Missing required attribute
![missing required attribute 2](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/missing%20required%20attribute%202.png?attachauth=ANoY7crUusYb5ceBtV4BkDxDUABm1qDe_zQIy5471D5Lyn1-yTg4blqI5qQcamzqjvN5xY2SMkq36n1DWbPMQ5FnRdseBkLX5fOtrXLmNesoOcLCvZR6cMdQ1hTvu7zSR_-ylyJiZFYXdYwL3fyiaK5cy2HQRDt1OTkUXic4vfLBoaB8k8gMF1fStV2Iz8bmyTg-2TQb45HwHjkYFAl-53tGtAIgev8XvnYlerEmuRSp1ujvBIvebZim_WtQLdOA839qcs8wHfI_&attredirects=0)

Attribute with invalid type
![Attribute with invalid type](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/invalid%20string%20parameter.png?attachauth=ANoY7coEYTjIxm6-ri4zXb1sNcANfoLHGhMhnpgLCqcd3S8sXAKfQNGux_ZMhzFUxwfFzjYnNGedkmyIQEny-plR0DBulBg4mx0hnW0hNvV5-jErAqThhIjV3P_lHOqQLqnKwKvFJKflkbJIH71mv4YvNt_MYqB-O7kY94EVrCdmYuf9boEVRKnugvxwFVraRQYuNeGABGBUIiBmV9vaMf4zJhUBDwSG0gMXhVzNsPGfFCnBR3a77BLLpnthoGqlrWnNISCce2eQ&attredirects=0)

Calling the function with only required attributes or all attributes does not raise any warnings and works as below;

Required attributes
![required attributes](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/required%20parameters.png?attachauth=ANoY7cpAIohM2QVAU1Vp2laWVFBdld55fMIxPQg36LhdUFJ5cnzPz489rhRX0J1guVtqM4nKJGEPz_z7rkbyMro1DF-lG23zFhR61nKEhE-rvyBGLzUOZ-ZmwlyxKLCUBwC-uI8LIGKL7VzOZBvGSkrcFi22WrG6Wg49tRV2RTo44YMTgr_GmERNITGg8WkDPNw3rQWCGN_3oq3fBTA-29dOPNz5gkecSkZ2_cEQ04xGGjtX4oWsvQ1mf_Ptce2_aXPezUSAzwCe&attredirects=0)

All attributes
![all attributes](https://81bac6a8-a-62cb3a1a-s-sites.googlegroups.com/site/thebadmanstestsite/testing/all%20parameters.png?attachauth=ANoY7crCv5KxFo4Y3Xzs6n4ST1zND-YfrYoNCRUglD7U3FAvL17ebSHmvbHvCvgZcjYSFRvbhMTecITLH4dVraSb3FZI-kNZ5xqA5yLOHD1d_FAd13AI5eXYVF_Pj9oqi8aw-lSVIpx1ejp8lNqrYJ2i988wWHU4v52UvVbT_SjaOW-yqYERaJcmsZ3GCncBmozQeh04wHCOYa1nLmfiCbYCoFtffLDcM1_s566J1WbCpkXcA7UrHks%3D&attredirects=0)

## Interfaces vs classes
Below are key differences;
1. Interfaces are implemented by classes. Classes are inherited by classes and interfaces using the `extends` keyword. When an interface extends a class, it inherits it's members without their implementations. Interfaces can also extend other interfaces which allows you to quickly copy members from one interface to another providing more flexibility and reusability
2. Classes can be instantiated (objects can be created from classes using `new` keyword) while interfaces can be instantiated by assigning an object literal (See example on `readonly` above
3. Variables can be defined and methods implemented in classes while they can only be declared in interfaces
