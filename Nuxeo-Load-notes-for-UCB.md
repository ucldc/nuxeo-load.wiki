# Nuxeo Load notes for UCB

Loading a collection into Nuxeo basically consists of 2 steps:

1. load files
1. load metadata

Both make use of the [pynux](https://github.com/ucldc/pynux) library, which is a python wrapper for the [Nuxeo REST API](http://doc.nuxeo.com/display/NXDOC/REST+API).

This all assumes you're working on nuxeo-stg.cdlib.org, which has Nuxeo and pynux installed, and that you have sufficient permissions.

## Load Files

### Simple

At its most basic, this entails using pynux's [pifolder](http://ucldc.github.io/pynux/#pifolder) command to load a folder of content. For example:

    pifolder --leaf_type SampleCustomPicture \
      --input_path /apps/content/new_path/UCM/MercedMugbook \
      --target_path /asset-library/UCM/ \
      --folderish_type SampleCustomPicture

This assumes that the /asset-library/UCM/MercedMugbook folder does not exist on Nuxeo yet. If the folder does already exist, use the _--skip_root_folder_creation_ option like so:

    pifolder --leaf_type SampleCustomPicture \
      --input_path /apps/content/new_path/UCM/MercedMugbook \
      --target_path /asset-library/UCM/ \
      --folderish_type SampleCustomPicture
      --skip_root_folder_creation

#### Prep Files for Loading

In practice, it is often necessary to do a bit of prep work on the "raw" files that we receive from contributors in order to get them ready for the above ingest process, for example removing extraneous/duplicate files, normalizing filenames, etc. Not sure if you'll be doing this as well? 

In any case, we hard link the files into a new, organized directory structure rather than copying them, in order to save space. We've named the scripts that do this _*relink.py_, for example: [uci-oral-histories-relink.py](https://github.com/ucldc/nuxeo-load/blob/master/file-only-collections/uci-oral-histories-relink.py)

In general, the "raw" files are in /apps/content/raw_path and the organized/hardlinked files are in /apps/content_new_path.

## Complex 





