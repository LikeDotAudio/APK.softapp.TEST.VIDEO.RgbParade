# Development ideas: TEST.VIDEO.RgbParade

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`drawParadeReal` in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/scopes-video.ts` plots a density for each channel on an IRE axis from -10 to 110, with majors each 20 IRE.

The three phases in the animation are offsets of a sine (`idx * 2`). A real parade shows the three channels level on neutral grey, which is what the operator looks for.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/RgbParade`. It points to a bus output that the code does not have yet.
