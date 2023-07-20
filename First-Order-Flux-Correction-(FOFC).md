# Activation

The First Order Flux Correction (FOFC) can be activated in the runtime. The parameter `fofc` needs to be added in the `<hydro>` block of the input file.

```
<hydro>
fofc = true
```

# Implementation

The current implementation is taken from FOFC in Athena-K.

FOFC is implemented in `Hydro::FirstOrderFluxCorrection` (which is defined in `hydro/first_order_flux_correction.cpp`) and called in the `CALC_HYDFLX` task (or `TimeIntegratorTaskList::CalculateHydroFlux`). The current implementation only works for the 2 step integrators and non-relativistic isothermal/adiabatic hydro/MHD. FOFC consists of three major steps as follows.

## 1. Prediction for the next state
   
   With FOFC, immediately after the calculation of $F({\tt u0})$ (which includes diffusive fluxes), 
   we first estimate the resulting $u$ and store it to a new array `utest_`. 
   For the 2 step integrator (`rk2` and `vl2`), the integration step (at each substep) can be written as 

$$ {\tt u0} = \gamma_0 {\tt u0} + \gamma_1 ({\tt u1} + \delta {\tt u0}) + \beta \Delta t F({\tt u0}) $$

   where $\beta$, $\gamma_0$, $\gamma_1$, and $\delta$ are the weighting factors that vary among integrators and ${\tt u0}$ and ${\tt u1}$ are the memory register names for conserved variables used in the code.
 
   The actual call in the `TimeIntegratorTaskList::IntegrateHydro` consists of three steps (using `MeshBlock::WeightedAve` and `Hydro::AddFluxDyvergence` functions).
   * ${\tt u1} = {\tt u1} + \delta {\tt u0}$
   * ${\tt u0} = \gamma_0 {\tt u0} + \gamma_1 {\tt u1}$
   * ${\tt u0} += \beta \Delta t \Delta\cdot F({\tt u0})$

   In FOFC, we simply merge the first two steps in one for-loop and use the `Hydro::AddFluxDivergence` function to handle the last step as in the actual integrator (so that it can handle the non-uniform grid consistently).

   > For MHD, we need the updated cell-centered magnetic field `bcc` to calculate the internal energy from the total energy. 
   > In FOFC, a new cell-centered magnetic field is directly calculated in a similar manner and stored into `bcctest_`.
   > Here, the prediction for `bcc` simply uses the area-averaged EMF returned by the Riemann solver 
   > and assumes uniform grid spacing (the latter can be improved later).
   > In actual integration, the magnetic field is updated using the line-averaged corner EMF. 
   > Since applying this complicates FOFC too much, Athena-K elects the simplest but reasonably good approach, which we follow here.

   > Note that the original implementation in Athena basically uses actual updated conserved variables for tagging and _rollback_ using the saved first-order flux (which is calculated in the first prediction step of the VL integrator). This gives better knowledge on where to apply FOFC but complicates the implementation _a lot_.

## 2. Tagging bad cells

   Once `utest_` and `bcctest_` are calculated, we pass them to `ConservedToPrimitiveTest` to tag the cells that need correction. We employ a new boolean array member `fofc_` in the `EOS` class for tagging. 

## 3. Applying FOFC

   For the cell that needs FOFC, we replace the fluxes on the 6 faces (in 3D) with the first-order LLF flux. Then, the diffusive fluxes are added back. Note that the _corrected_ hydro fluxes are passed to all other component updates (Field, Scalar, CR). 


# Comments

## Performance

Because FOFC adds additional full for-loop cycles for integration and bad cell tagging, there is always a performance overhead even if the problem doesn't incur FOFC.

The overhead of FOFC is about 10% of the total computation. (Need to be quantified more.)

## Other notes

Because the prediction doesn't include the source terms, if source terms are main reason for failure, FOFC will unlikely solve the problem entirely. A fix using neighbor cell averaging (flag first and then apply 6-cell averaging) is also implemented (`hydro/neighbor_flooring=true`).

When neighbor-cell averaging is applied it is applied to all active and ghost zones. Since the neighbor-averaging process for ghost zones at the edge of the `MeshBlock` doesn't include its neighbors, the averaging may give a different answer for that ghost zone than for the active zone that it corresponds to. Since there isn't boundary communication before the next integration step, this can cause different fluxes to be estimated on different `MeshBlock`s. A simple way to avoid this is to add an extra ghost zone beyond the ones needed for reconstruction. This way the ghost zones that you need for reconstruction will still have all of the information necessary to perform neighbor-averaging in exactly the same way as the corresponding active zone. The extra ghost zones (if they need to be averaged) will still be averaged incorrectly, but that's fine since you don't need them to be correct. With the flag and apply strategy, the averaging also works exactly the same way on each `MeshBlock`, rather than depending on the order in which things are averaged.