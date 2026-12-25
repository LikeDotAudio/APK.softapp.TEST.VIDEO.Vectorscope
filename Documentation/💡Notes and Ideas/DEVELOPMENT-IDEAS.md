# Development ideas: TEST.VIDEO.Vectorscope

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`drawVectorReal` in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/scopes-gamut.ts` plots the colour difference points, coloured by their pixel, with the circle, the cross hairs and a skin line at -2.15 radians.

The reference draws no 75% or 100% target boxes either. The tile text therefore asks for more than the present working scope in SPOG gives.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/Vectorscope`. It points to a bus output that the code does not have yet.
