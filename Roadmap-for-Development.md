# To-Do list of various possible enhancements:

## General
- continue improving user documentation
- increase test suite coverage
- improve integration with other STScI data analysis tools
- enhancements in Poppy library, eg antialiased apertures

## JWST
- Update SI WFE code to interpolate between field points, to yield PSFs at any location on the detector
- Add model functionality for pupil shear and focal plane distortions
- Integrate models for time-dependent OPDs based on work by Van Gorkom. See on STScI central store in tel/share/Thermal_Drift/Ball. _Work in progress by @kjbrooks_
- Very large scale PSFs (5+ arcmin), as requested by NIRCam team. Will probably need special handling. 

    * OTE OPD models at very high resolution? 

- Update alignments based on ISIM CV3 optical metrology results for pupil shear, rotation etc. 

    * including in particular for MIRI coronagraphy which is particularly sensitive

- Add standalone post processor function(s) to add detector effects such as IPC and for MIRI the intra-chip scattering (interface with model by Andras Gaspar)
 - Better integrate LOM for aberrated PSFs throughout OTE commissioning. _Work in progress by @mperrin_
 - Docs improvements, including JDox. 
 - Improved handling of detector pixel MTF explicitly, like TinyTin
 - Assess possible need for Fresnel propagation model for tertiary mirror 

## WFIRST

- Add blue filter (actually literally red, but is bluest filter on WFI). _work in progress by @robelgeda_
- Update to Cycle 7 optical models. _work in progress by @robelgeda_
- Docs improvements