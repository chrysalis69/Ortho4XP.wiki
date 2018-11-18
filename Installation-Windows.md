# Installation on Windows
## Requirements
1. Miniconda [https://conda.io/miniconda.html](https://conda.io/miniconda.html)
2. Ortho4XP [https://github.com/oscarpilote/Ortho4XP/archive/master.zip](https://github.com/oscarpilote/Ortho4XP/archive/master.zip)

## Installation
Run `anaconda prompt` from application launcher
### Setup conda virtual environment
##### 1. List environments
    conda info --envs
##### 2. If there is no ortho4XP environment create a new one
    conda create -n ortho4XP python=3.6
##### 3. Activate environment and install requirements
    conda activate ortho4XP
    conda install Pyproj Numpy Gdal Shapely Rtree Pillow
    pip install requests

### Extract ortho4XP
Unzip ortho4XP somewhere that has enough space, this thing is a space hog once it starts downloading tiles

## Running ortho4XP
Run `anaconda prompt` from application launcher

    cd <ortho4XP_folder>
    conda activate ortho4XP
    python Ortho4XP_v130.py

## Configuration
Once ortho4XP is open, click the config button and change the following 2 values:

    custom_scenery_dir => <X_plane_ROOT>/Custom Scenery
    custom_overlay_src => <X_plane_ROOT>/Global Scenery/X-Plane 11 Global Scenery

These settings tells ortho4XP where to put the generated tiles, and from where to build overlays for towns and roads.

## Generating Maps
1. The default window is pretty useless, so rather open the map (click the globe/earth button)
2. Find the tiles you want and mark them with `shift+click`
3. Once you have all the tiles marked, select everything under `Batch build tiles` and click batch build. You should see logs in the main window as the app is creating the tiles.

## Copy Tiles
1. You'll have to copy the new tiles to `<X_plane_ROOT>/Custom Scenery` which will be in `<ortho4XP_folder>\Tiles`
2. Start X-plane
3. Stop X-plane
4. Edit <X_plane_ROOT>/Custom Scenery/scenery_packs.ini and move the zOrtho tiles to the bottom, and yOrtho4XP_Overlays just about those.
