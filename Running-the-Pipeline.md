# Running the Pipeline

This page will soon give you a detailed guide on how to download and run the pipeline.

## Testing the Pipeline on Example Data

Regardless of the method you choose on running the Pipeline, you may want to download example data.
You can read up on downloading example data in this wiki page: https://github.com/RUB-Bioinf/HT-PropagatedNeuriteSkeletonization/wiki/Example-Data

## Needed libraries:

Download these libraries prior to running the pipeline:

 * [Boost](http://www.boost.org/)
 * [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) (header only)
 * [OpenCV 3](http://opencv.org/)

# The Pipeline and your OS

Depending on your operating system, you may need to take different steps when running the pipeline.
Read up on the differences in the articles below.

## Linux

Install the needed libraries, listed above.

```
mkdir build
cd build/
cmake .. -DCMAKE_BUILD_TYPE=Release
make
```

The program is now in bin/

To use it on an example:

```
./soft_2dskeletonization --img ../ressources/rat.png --output
```

To compute a Voronoi skeleton:

```
./soft_2dskeletonization --img ../ressources/rat.png --epsilon 0.0 --output
```

## Windows

Instructions TBA