# Current state
(In case we really get lost.)

30.11 - Lorik
#### hloc_on_eds_01_peanuts_light.ipynb
- reconstructs a 3D point cloud from a certain nb of images from the EDS dataset 01_peanuts_light using SfM
- compares the estimated camera poses of the images used for constructing the map with the provided ground-truth poses
- locates a query image, compares its position with the ground truth
- uses: COLMAP, hloc
- main parameter:
    - n: the reconstruction of the 3D point cloud uses every n-th image out of the 1856 images that are present in 01_peanuts_light
- other details:
    - the code is built s.t. a query image can't be the same as or close to an image used to build the map
