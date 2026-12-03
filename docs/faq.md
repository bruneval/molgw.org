# Frequently Asked Questions

*The list of answered questions is being built. If your question is not in the list, please contact us.*

You may also consult the [Discussions](https://github.com/molgw/molgw/discussions) section on our github page.


## Compilation

??? question "The compiler does not understand some Fortran syntax"

    **Symptom:** the Fortran compiler complains about modern syntax, such as `c%re` for the real part of a complex number, or `class(*)` for polymorphic data.

    **Answer:** use a newer Fortran compiler, for instance gfortran ≥ 11, flang ≥ 19, or Intel ifx.

??? question "The linker does not find some mathematical functions"

    **Symptom:** at linking time, the compiler complains about missing mathematical functions, for instance `undefined reference to 'sqrtq'`.

    **Answer:** LIBCINT was compiled with quadruple-precision maths in C.
    Add `-lquadmath` in `my_machine.arch`:
    ```sh
    LIBCINT=-lcint -lquadmath
    ```

??? question "Should I use LIBINT or LIBCINT?"

    **Answer:** use **LIBCINT**. It is easier to compile and faster to run.
    LIBINT is still supported, but deprecated.

    Please consult the [tutorial about compilation](tuto_compilation.md) for help.


## Running the code

??? question "The job crashes with an "End of file" error"

    **Symptom:**
    ```sh
    At line XXX of file m_inputparam.f90 (unit = 5, file = 'stdin')
    Fortran runtime error: End of file
    ```

    **Answer:** the input file name is missing in the command line, so that **MOLGW** tried to read the input from the standard input.
    The correct use of **MOLGW** is simply
    ```sh
    ./molgw inputfile > outfile
    ```

??? question "Segmentation faults occur with OPENMP"

    **Symptom:** the code crashes with a segmentation fault when running with several OPENMP threads.

    **Answer:** the OPENMP threads may be short of memory. Increase it with
    ```sh
    export OMP_STACKSIZE=512M
    ```
    and run again.


## DFT / HF ground-state

??? question "The SCF cycles do not converge. What should I do?"

    **First, check the input file:**

    - the number of electrons and the spin configuration;
    - the geometry of the molecule, with a visualizer;
    - that **MOLGW** does not start from a wrong RESTART file left by a previous run on another molecule.
    The RESTART procedure is very permissive and allows for very unusual restarts.

    **Then, tune the SCF procedure.** Try, in order of increasing difficulty and decreasing success rate:

    1. **Looser convergence:** decrease the desired accuracy with `tolscf=5.0e-4` for instance. The default value is often way too tight.
    2. **Longer Pulay history:** increase `npulay_hist` (but not too much).
    3. **Finite temperature** (metallic systems or small HOMO-LUMO gap): `temperature=0.1` for instance.
    4. **Damping** (metallic systems or small HOMO-LUMO gap, where charge sloshing may occur): the simple density-matrix linear damping `density_matrix_damping=0.5` for instance.
    5. **Kerker preconditioning** (elongated metallic systems: chains, wires, large clusters): damps the long-range charge oscillations with `kerker_k0=0.4` for instance.
    Values between 0.3 and 0.5 bohr$^{-1}$ are a good start. It requires an auxiliary basis set (`auxil_basis`).
    6. **Less linear dependence in the basis set:** increase `min_overlap` to 1.0e-4 or 1.0e-3 for instance.
    7. **No Pulay mixing at all:** `mixing_scheme='simple'` (works for isolated atoms or diatomic molecules).
    8. **Level shifting** to open up the HOMO-LUMO gap with `level_shifting_energy`.
    Be careful: it may converge very smoothly to a local minimum and stay there forever.

??? question "**MOLGW** does not read an old RESTART file"

    **Answer:** from time to time, the format of the RESTART files changes, and the old files cannot be read anymore.
    Compatibility is not ensured by the developers.

    Either run the calculation again from scratch, or stick to the **MOLGW** version that generated the RESTART file.


## $GW$ calculation

??? question "What is the largest system **MOLGW** can calculate within $GW$?"

    **Answer:** it mostly depends on the basis set size and on the number of electrons.
    In general, the most time-consuming and memory-limiting step is the diagonalization of the polarizability in the transition basis (Casida-like equation).
    Evaluate the size of the product basis as

    $$
    N_{t} = N_\mathrm{occ} \times N_\mathrm{virtual} \times N_\mathrm{spin}
    $$

    The memory requirement scales as $N_{t}^2$ and the CPU time goes as $N_{t}^3$.
    As an example, a $150,000 \times 150,000$ matrix diagonalization takes about 2 hours on 512 cores on a 2018 supercomputer.

    To go further:

    - set `frozencore='yes'` to limit the number of active occupied states without much loss of accuracy;
    - compile **MOLGW** with [ELPA](tuto_compilation.md) and use it for the diagonalization with `postscf_diago_flavor='L'` (CPU) or `postscf_diago_flavor='G'` (GPU);
    - if you are *just* interested in the HOMO/LUMO region, use the Padé analytic continuation approach.
    It avoids the diagonalization at the expense of a quadrature in the imaginary frequencies.
    See the [tutorial](tuto_gw.md) for more details.

??? question "Why does the first iteration of ev$GW$ (or $G_nW_n$) differ from $G_0W_0$?"

    **Answer:** for speed and simplicity, ev$GW$ evaluates the self-energy at the previous quasiparticle energy

    $$
      \Sigma_c(\epsilon_i^{(n-1)})
    $$

    instead of

    $$
      \Sigma_c(\epsilon_i^{(n)})  .
    $$

    This avoids the calculation of multiple frequencies and skips the graphical solution technique.
    Once the self-consistency is reached, $\epsilon_i^{(n-1)}=\epsilon_i^{(n)}$, and the final result is insensitive to this technical choice:
    the self-energy is evaluated at the correct self-consistent quasiparticle energy!

??? question "How to use **MOLGW** with many CPUs?"

    **Answer:** a few settings make a large difference when running on many MPI tasks.

    - **Choose a better SCALAPACK grid for the 3-center integrals** with `eri3_nprow` and `eri3_npcol`.
    By default, the 3-center integrals $(\alpha\beta|P)$ are distributed over the auxiliary basis functions $P$ only.
    This distribution is the most convenient for the SCF and $GW$ parts, but it is not adequate for the calculation of the integrals themselves.
    `eri3_nprow` and `eri3_npcol` change the distribution during this preparation step only:
    the rest of the calculation still uses the distribution over $P$.
    Their product must be equal to the number of MPI tasks, otherwise **MOLGW** decides on its own.
    A grid with balanced numbers of rows and columns is usually more efficient, for instance `eri3_nprow=32` and `eri3_npcol=64` for 2048 MPI tasks.
    - **Use ELPA for the diagonalizations.** Compile **MOLGW** with [ELPA](tuto_compilation.md) and select it with
    `postscf_diago_flavor='L'` (CPU) or `postscf_diago_flavor='G'` (GPU) for the $GW$ part,
    and with `scf_diago_flavor` for the SCF cycles.


## BSE / TDDFT calculation

??? question "BSE on top of QS$GW$ asks for an `ENERGY_QP` file"

    **Symptom:** **MOLGW** keeps asking for an `ENERGY_QP` file when running BSE after QS$GW$.

    **Answer:** the `ENERGY_QP` file is meant for one-shot $GW$ runs. In QS$GW$, it is not needed.
    Skip the reading of `ENERGY_QP` by asking for a tiny scissor shift of the energies: `scissor=0.00001`.

??? question "Linear-response TDDFT calculations are very slow"

    **Answer:** the construction of the TDDFT kernel can be expensive.

    - Use the resolution-of-the-identity approximation for the TDDFT kernel with `tddft_kernel_auxil='yes'`: it speeds up the calculation, at the price of more memory.
    - Use a smaller integration grid, without much loss of accuracy, with `tddft_grid_quality='medium'`.

??? question "The solver complains that matrix (A-B) is not positive definite"

    **Answer:** if (A-B) is not positive definite, this usually means that the singlet ground-state is metastable against a triplet ground-state.
    As a consequence, BSE or TDDFT would have negative neutral excitations.

    Switching on the Tamm-Dancoff approximation with `tda='yes'` may solve the problem numerically.
    The literature about the singlet/triplet instability is vast in the TDDFT community.
