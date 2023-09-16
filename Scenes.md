# Scene config files

The parsing of the scene config files is done by the [libconfig++](https://hyperrealm.github.io/libconfig/) library.

## Example

This is an example of scene config file

```txt
# Configuration of the camera
camera :
{
    # The resolution of the image
    resolution = {
        width = 1280;
        height = 720;
    };
    # The number of ray per pixel
    samples = 100;
    # The position of the camera
    look_from = {
        x = 278.0;
        y = 278.0;
        z = -800.0;
    };
    # The point the camera is looking at
    look_at = {
        x = 278.0;
        y = 278.0;
        z = 0.0;
    };
    # The up vector of the camera
    up = {
        x = 0.0;
        y = 1.0;
        z = 0.0;
    };
    # The field of view of the camera
    fieldOfView = 40.0; # In degree
    # The aspect ratio of the camera
    aspectRatio = {
        width = 16.0;
        height = 9.0;
    };
    # The aperture of the camera
    aperture = 0.0;
    # The distance to the focus point
    diskToFocus = 10.0;
};

# Primitives in the scene
primitives :
{
    # List of Primitives

    # List of Rectangle
    YZrectangle = (
        {
            y0 = 0.0;
            y1 = 555.0;
            z0 = 0.0;
            z1 = 555.0;
            k = 555.0;
            material = {
                name = "Lambertian";
                color = {
                    r = 0.12;
                    g = 0.45;
                    b = 0.15;
                };
            };
        },
        {
            y0 = 0.0;
            y1 = 555.0;
            z0 = 0.0;
            z1 = 555.0;
            k = 0.0;
            material = {
                name = "Lambertian";
                texture = {
                    name = "solidColor";
                    color = {
                        r = 0.65;
                        g = 0.05;
                        b = 0.05;
                    };
                };
            };
        }
    );
    XZrectangle = (
        {
            x0 = 213.0;
            x1 = 343.0;
            z0 = 227.0;
            z1 = 332.0;
            k = 554.0;
            material = {
                name = "diffuseLight";
                color = {
                    r = 15.0;
                    g = 15.0;
                    b = 15.0;
                };
            };
            transform = {
                FlipFace = {};
            };
        },
        {
            x0 = 0.0;
            x1 = 555.0;
            z0 = 0.0;
            z1 = 555.0;
            k = 0.0;
            material = {
                name = "Lambertian";
                texture = {
                    name = "solidColor";
                    color = {
                        r = 0.65;
                        g = 0.05;
                        b = 0.05;
                    };
                };
            };
        },
        {
            x0 = 0.0;
            x1 = 555.0;
            z0 = 0.0;
            z1 = 555.0;
            k = 555.0;
            material = {
                name = "Lambertian";
                color = {
                    r = 0.73;
                    g = 0.73;
                    b = 0.73;
                };
            };
        }
    );
    XYrectangle = (
        {
            x0 = 0.0;
            x1 = 555.0;
            y0 = 0.0;
            y1 = 555.0;
            k = 555.0;
            material = {
                name = "Lambertian";
                color = {
                    r = 0.73;
                    g = 0.73;
                    b = 0.73;
                };
            };
        }
    );
    # List of cube
    cube = (
        {
            p0 = {
                x = 0.0;
                y = 0.0;
                z = 0.0;
            };
            p1 = {
                x = 165.0;
                y = 330.0;
                z = 165.0;
            };
            material = {
                name = "Metal";
                color = {
                    r = 0.8;
                    g = 0.85;
                    b = 0.88;
                };
                fuzz = 0.0;
            };
            transform = {
                rotate = {
                    degree = 15.0;
                };
                translate = {
                    x = 265.0;
                    y = 0.0;
                    z = 295.0;
                };
            };
        }
    );

    spheres = (
        {
            x = 190;
            y = 90;
            z = 190;
            r = 90;
            material = {
                name = "Dielectric";
                refIdx = 1.5;
            };
        }
    );
};

# List of Lights
lights :
{
    ambient = 0.0; # Background color -> create a calcul

    # List of PointLights
    point = (
        {
            x = 190;
            y = 90;
            z = 190;
            r = 90;
            material = {
                name = "none";
            }
        }, # Create a Sphere with a radius of 90 in default value and AMaterial() for material;
        {
            x = 213;
            y = 343;
            z = 227;
            r = 90;
            material = {
                name = "none";
            }
        }
    );
};

```

## Legend

A line starting with `#` is a comment and will be ignored by the parser.
A section is defined by a name followed by a colon `:` and a block of data between curly braces `{}`. Example :

```txt
camera :
{
    [...]
};
```

:warning: The order of the sections is important. You need to define the camera section before the primitives section, and the primitives section before the lights section.
The order of the primitives in the primitives section is not important.

:warning: You need to respect the types of the data. For example, the resolution of the camera is defined by a block of data `{ width = 1920; height = 1080; }` and not by a list of data `[1920, 1080]`. And width and height are integers, not floats.
If you do not respect the types, the parser will not be able to parse the file and will return an error.

## Camera

The camera needs all of these parameters to be defined :

- `resolution` : Resolution of the image to render (1920x1080 by default)
- `look_from` : Position of the camera
- `look_at` : Position where the camera is looking at
- `up` : Up vector of the camera
- `fieldOfView` : Field of view of the camera (72.0 by default)
- `aspectRatio` : Aspect ratio of the camera (16.0 / 9.0 by default)
- `aperture` : Aperture of the camera (0.0 by default)
- `diskToFocus` : Disk to focus of the camera (10.0 by default)

## Primitives

The primites section contains all the primitives of the scene.

This is the list of primitives that can be defined :

- `spheres` : List of spheres
- `planes` : List of planes
- `cylinders` : List of cylinders
- `cones` : List of cones
- `cubes` : List of cubes
- `limitedCylinders` : List of limited cylinders
- `limitedCones` : List of limited cones
- `XYrectangles` : List of XY rectangles
- `XZrectangles` : List of XZ rectangles
- `YZrectangles` : List of YZ rectangles
- `triangles` : List of triangles

### Spheres

A sphere is defined by a position, a radius and a material.

```txt
spheres = (
    {
        x = 190;
        y = 90;
        z = 190;
        r = 90;
        material = {
            name = Dielectric;
            refIdx = 1.5;
        };
    }
);
```

For the material part, refer to the [materials section](#materials).

### Planes

A plane is defined by an axis, a position, a color and a material.

```txt
planes = (
    {
        axis = "Z";
        position = -20;
        color = { r = 64; g = 64; b = 255; };
        material = {
            name = Lambertian;
            albedo = { r = 0.5; g = 0.5; b = 0.5; };
        };
    }
);
```

For the material part, refer to the [materials section](#materials).

### Cylinders

A cylinder is defined by a position, a radius, a color and a material.

```txt
cylinders = (
    {
        x = 190;
        y = 90;
        z = 190;
        r = 90;
        color = { r = 64; g = 64; b = 255; };
        material = {
            name = Lambertian;
            albedo = { r = 0.5; g = 0.5; b = 0.5; };
        };
    }
);
```

The Limited version is defined by the same parameters, plus a `height`.

```txt
limitedCylinders = (
    {
        x = 190;
        y = 90;
        z = 190;
        r = 90;
        height = 100;
        color = { r = 64; g = 64; b = 255; };
        material = {
            name = Lambertian;
            albedo = { r = 0.5; g = 0.5; b = 0.5; };
        };
    }
);
```

For the material part, refer to the [materials section](#materials).

### Cones

A cone is defined by a position, a radius, a color and a material.

```txt
cones = (
    {
        x = 190;
        y = 90;
        z = 190;
        r = 90;
        color = { r = 64; g = 64; b = 255; };
        material = {
            name = Lambertian;
            albedo = { r = 0.5; g = 0.5; b = 0.5; };
        };
    }
);
```

The Limited version is defined by the same parameters, plus a `height`.

```txt
limitedCones = (
    {
        x = 190;
        y = 90;
        z = 190;
        r = 90;
        height = 100;
        color = { r = 64; g = 64; b = 255; };
        material = {
            name = Lambertian;
            albedo = { r = 0.5; g = 0.5; b = 0.5; };
        };
    }
);
```

For the material part, refer to the [materials section](#materials).

### Cubes

A cube is defined by a position, a size, a color and a material.

```txt
cube = (
    {
        p0 = {
            x = 0.0;
            y = 0.0;
            z = 0.0;
        };
        p1 = {
            x = 165.0;
            y = 330.0;
            z = 165.0;
        };
        material = {
            name = "Metal";
            color = {
                r = 0.8;
                g = 0.85;
                b = 0.88;
            };
            fuzz = 0.0;
        };
    }
);
```

We have 3 declinations of the cube :

- `cubes` : A cube with all the faces
- `XYrectangles` : A rectangle in the XY plane
- `XZrectangles` : A rectangle in the XZ plane
- `YZrectangles` : A rectangle in the YZ plane

The YZ version is defined like this :

```txt
YZrectangle = (
    {
        y0 = 0.0;
        y1 = 555.0;
        z0 = 0.0;
        z1 = 555.0;
        k = 555.0;
        material = {
            name = "Lambertian";
            color = {
                r = 0.12;
                g = 0.45;
                b = 0.15;
            };
        };
    }
);

The XZ version is defined like this :

```txt
XZrectangle = (
    {
        x0 = 213.0;
        x1 = 343.0;
        z0 = 227.0;
        z1 = 332.0;
        k = 554.0;
        material = {
            name = "diffuseLight";
            color = {
                r = 15.0;
                g = 15.0;
                b = 15.0;
            };
        };
    }
);
```

The XY version is defined like this :

```txt
XYrectangle = (
    {
        x0 = 0.0;
        x1 = 555.0;
        y0 = 0.0;
        y1 = 555.0;
        k = 555.0;
        material = {
            name = "Lambertian";
            color = {
                r = 0.73;
                g = 0.73;
                b = 0.73;
            };
        };
    }
);
```

For the material part, refer to the [materials section](#materials).

### Triangles

A triangle is defined by 3 points and a material.

```txt
triangles = (
    {
        pa = {
            x = 0.0;
            y = 0.0;
            z = 0.0;
        };
        pb = {
            x = 165.0;
            y = 330.0;
            z = 165.0;
        };
        pc = {
            x = 165.0;
            y = 0.0;
            z = 165.0;
        };
        material = {
            name = "Metal";
            color = {
                r = 0.8;
                g = 0.85;
                b = 0.88;
            };
            fuzz = 0.0;
        };
    }
);
```

## Lights

The lights section contains all the lights of the scene.

This is the list of lights that can be defined :

- `ambient` : Ambient light
- `diffuse` : Diffuse light
- `point` : Point light
- `directional` : Directional light

### Ambient

The ambient light is defined by a value between 0.0 and 1.0.

```txt
ambient = 0.4;
```

### Diffuse

The diffuse light is defined by a value between 0.0 and 1.0.

```txt
diffuse = 0.6;
```

### Point

The point light is defined by a position, a radius and a material.


```txt
point = (
    { x = 400; y = 100; z = 500; r = 100; material = { name = "none"; }; }
);
```

### Directional

The directional light is defined by a direction and a material, a radius and a material.

```txt
directional = (
    { x = 400; y = 100; z = 500; r = 100; material = { name = "none"; }; }
);
```

## Materials

This is the list of materials that can be defined :

- `Lambertian` : Lambertian material
- `Metal` : Metal material
- `Dielectric` : Dielectric material
- `diffuseLight` : Diffuse light material

### Lambertian

The Lambertian material is defined by an color.

```txt
material = {
    name = Lambertian;
    color = { r = 0.5; g = 0.5; b = 0.5; };
};
```

### Metal

The Metal material is defined by an color and a fuzz.

```txt
material = {
    name = Metal;
    color = { r = 0.5; g = 0.5; b = 0.5; };
    fuzz = 0.0;
};
```

### Dielectric

The Dielectric material is defined by a refraction index.

```txt
material = {
    name = Dielectric;
    refIdx = 1.5;
};
```

### Diffuse light

The Diffuse light material is defined by a color.

```txt
material = {
    name = diffuseLight;
    color = { r = 0.5; g = 0.5; b = 0.5; };
};
```

## Transformations

You can apply transformations to the primitives.

This is the list of transformations that can be applied :

- `translate` : Translate the primitive
- `rotate` : Rotate the primitive
- `scale` : Scale the primitive

### Translate

The translate transformation is defined by a vector.

```txt
translate = {
    x = 0.0;
    y = 0.0;
    z = 0.0;
};
```

### Rotate

The rotate transformation is defined by a vector.

```txt
rotate = {
    x = 0.0;
    y = 0.0;
    z = 0.0;
};
```

### Scale

The scale transformation is defined by a vector.

```txt
scale = {
    x = 0.0;
    y = 0.0;
    z = 0.0;
};
```
