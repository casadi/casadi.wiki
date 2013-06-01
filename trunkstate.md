The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [c0947b8781d0733aa163e000d20d05651e3640fa](https://github.com/casadi/casadi/commit/c0947b8781d0733aa163e000d20d05651e3640fa), changelist b57608b, 734f329, abb5f5e, acc8347, cfd60e7, 81bc4c4, a97f93b, f4dadc0, e9db284, 8b9f71b, ca1721b, 08caa65, 71078da, 511c2c1, 0286147, 2f47307, 353a199, 11e14fd, bbdcfb9, 0b7a72a, 6c0c72c, 3ca8255, dab01c5, 13527f7, eeb013a, d712e94, 21f5517, c0947b8. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. parallelizer.py
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. veccat.py
21. limitPrinting.py
22. printme.py
23. dotdraw.py
24. callback.py
25. KinsolSolver.py
26. NewtonImplicitSolver.py
27. NLPImplicitSolver.py
28. exacthessian.py
29. ipopt.py
30. LinearSolver.py
31. minmax.py
32. minmax.py
Ran 32 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. SXaddition.run
02. limitPrinting_c.run
03. range.run
04. all.run
Ran 4 tests, 0 fails.
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. structure.py
09. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 9 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. accessing_sx_algorithm.py
02. vdp_multiple_shooting.py
03. vdp_collocation.py
04. dae_collocation.py
05. mhe_spring_damper.py
06. simulation.py
07. vdp_collocation2.py
08. sensitivity_analysis.py
09. lqr_control.py
10. simple_nlp.py
11. ipopt_nl.py
12. rosenbrock.py
13. implicit_runge-kutta.py
14. biegler_10_1.py
15. vdp_indirect_single_shooting.py
16. vdp_indirect_multiple_shooting.py
17. vdp_single_shooting.py
18. rocket.py
19. dae_acado.py
20. dae_single_shooting_in_30_lines.py
21. thermodynamics_example.py
Ran 21 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp test_opencl.cpp nlp_codegen.cpp codegen_usage.cpp"
Running test in ../examples/cplusplus
01. parametric_nlp.cpp
02. rocket_single_shooting.cpp
03. sqpmethod_nl.cpp
04. knitro_nl.cpp
stdout_trigger 'deprecated' was raised.
05. rocket_mx_and_sx.cpp
06. cstr.cpp
07. multiple_shooting_from_scratch.cpp
08. sensitivity_analysis.cpp
09. test_csparse_casadi.cpp
10. vdp_multiple_shooting.cpp
11. ipopt_nl.cpp
12. propagating_sparsity.cpp
13. implicit_runge-kutta.cpp
14. worhp_nl.cpp
15. rocket_ipopt.cpp
16. det_minor_mx.cpp
Ran 16 tests, 0 fails.
cd '../documentation/users_guide/' && make snippets && cd ..
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/users_guide'
rm -f pytex_*
pdflatex -interaction=nonstopmode casadi-users_guide.tex
This is pdfTeX, Version 3.1415926-2.4-1.40.13 (TeX Live 2012/Debian)
 restricted \write18 enabled.
entering extended mode
(./casadi-users_guide.tex
LaTeX2e <2011/06/27>
Babel <v3.8m> and hyphenation patterns for english, dumylang, nohyphenation, lo
aded.
(/usr/share/texlive/texmf-dist/tex/latex/base/book.cls
Document Class: book 2007/10/19 v1.4h Standard LaTeX document class
(/usr/share/texlive/texmf-dist/tex/latex/base/bk12.clo))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphicx.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/keyval.sty)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphics.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/trig.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/graphics.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/pdftex-def/pdftex.def
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/infwarerr.sty)
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/ltxcmds.sty))))
(/usr/share/texlive/texmf-dist/tex/latex/tools/tabularx.sty
(/usr/share/texlive/texmf-dist/tex/latex/tools/array.sty))
(/usr/share/texlive/texmf-dist/tex/latex/a4wide/a4wide.sty
(/usr/share/texlive/texmf-dist/tex/latex/ntgclass/a4.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/amsfonts.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsmath.sty
For additional information on amsmath, use the `?' option.
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amstext.sty
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsgen.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsbsy.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsopn.sty))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/color.sty
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/color.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/dvipsnam.def))
(/usr/share/texmf/tex/latex/html/html.sty
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-generic.sty))
(/usr/share/texlive/texmf-dist/tex/generic/ifxetex/ifxetex.sty)
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/kvoptions.sty)
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/pd1enc.def)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/hyperref.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/url/url.sty))

Package hyperref Message: Driver: hpdftex.

(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hpdftex.def
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/rerunfilecheck.sty)))
(/usr/share/texlive/texmf-dist/tex/latex/tools/verbatim.sty) (./pytex.sty
(/usr/share/texlive/texmf-dist/tex/latex/fancyvrb/fancyvrb.sty
Style option: `fancyvrb' v2.7a, with DG/SPQR fixes, and firstline=lastline fix 
<2008/02/07> (tvz))
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.sty
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstmisc.sty)
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/etoolbox/etoolbox.sty
(/usr/share/texlive/texmf-dist/tex/latex/etex-pkg/etex.sty)

Package etoolbox Warning: Patching '\begin' failed!
(etoolbox)                '\AtBeginEnvironment' will not work.

))
No file casadi-users_guide.aux.
(/usr/share/texlive/texmf-dist/tex/context/base/supp-pdf.mkii
[Loading MPS to PDF converter (version 2006.09.02).]
) (/usr/share/texlive/texmf-dist/tex/latex/oberdiek/epstopdf-base.sty
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/grfext.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/epstopdf-sys.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/nameref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/gettitlestring.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsa.fd)
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsb.fd) [1{/var/lib/texmf/fo
nts/map/pdftex/updmap/pdftex.map}] [2] [3] [4]
Chapter 1.

LaTeX Warning: Reference `sec:syntax_differences' on page 5 undefined on input 
line 118.

[5] [6]
Chapter 2.
[7] [8]
Chapter 3.
(/usr/share/texlive/texmf-dist/tex/latex/base/omscmr.fd)
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstlang1.sty)
(./temp_pytex.py) [9] (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) [10] (./temp_pytex.py) [11]

LaTeX Warning: Reference `sec:ad_numeric' on page 12 undefined on input line 34
1.

[12]
Underfull \hbox (badness 10000) in paragraph at lines 369--370

(./temp_pytex.py) (./temp_pytex.py) [13] (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) [14] (./temp_pytex.py)
Underfull \hbox (badness 10000) in paragraph at lines 483--485

<mxdraw.pdf, id=159, 587.19376pt x 442.65375pt> <use mxdraw.pdf>

LaTeX Warning: Reference `chapter:integrators' on page 15 undefined on input li
ne 494.

[15 <./mxdraw.pdf>]
Overfull \hbox (1.7628pt too wide) in paragraph at lines 511--512
\OT1/cmr/m/n/12 trix mul-ti-pli-ca-tions and calls to \OT1/cmtt/m/n/12 SXFuncti
on \OT1/cmr/m/n/12 in-stances, can be con-verted into an \OT1/cmtt/m/n/12 SXFun
ction
[16]
Chapter 4.
(./temp_pytex.py) (./temp_pytex.py [17]) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) [18] (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) [19] (./temp_pytex.py
Overfull \hbox (8.57594pt too wide) in paragraph at lines 1--2
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][][][][] 
)
Overfull \hbox (8.579pt too wide) in paragraph at lines 2--700
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][] 
(./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py) [20]
Chapter 5.

LaTeX Warning: Reference `sec:fx' on page 21 undefined on input line 776.

[21] [22]
Overfull \hbox (2.40399pt too wide) in paragraph at lines 817--817
[]                           \OT1/cmtt/m/n/12 # of the oind-th output w.r.t. th
e iind-th input[] 
[23] [24]
Chapter 6.
[25] [26] [27] [28]
Chapter 7.
[29] [30]
Chapter 8.

Underfull \vbox (badness 1796) has occurred while \output is active [31]
[32] [33]

LaTeX Warning: Reference `eq:colldef' on page 34 undefined on input line 1062.


LaTeX Warning: Reference `eq:contdef' on page 34 undefined on input line 1067.

[34]
Chapter 9.
[35] [36]
Chapter 10.

Underfull \hbox (badness 10000) in paragraph at lines 1116--1116
[]|[]\OT1/cmtt/m/n/8 #include \

Underfull \hbox (badness 10000) in paragraph at lines 1116--1116
[]\OT1/cmtt/m/n/8 "casadi/casadi.hpp"

Underfull \hbox (badness 1303) in paragraph at lines 1117--1117
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1117--1117
[]|[]\OT1/cmtt/m/n/8 A <ENTER> \OT1/cmr/m/n/8 (in-ter-ac-tive),

Underfull \hbox (badness 4913) in paragraph at lines 1118--1118
[]|\OT1/cmr/m/n/8 Printing the \OT1/cmr/m/it/8 de-scrip-tion

Underfull \hbox (badness 1303) in paragraph at lines 1118--1118
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1118--1118
[]|[]\OT1/cmtt/m/n/8 A.print(); \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1120--1120
[]|[]\OT1/cmtt/m/n/8 ClassName \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1130--1130
[]|[]\OT1/cmtt/m/n/8 d = {'opt1':opt1} \OT1/cmr/m/n/8 or

Overfull \hbox (2.41682pt too wide) in paragraph at lines 1130--1130
[]\OT1/cmtt/m/n/8 d = {}; a['opt1'] = opt1| 

Underfull \hbox (badness 10000) in paragraph at lines 1130--1130
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Underfull \hbox (badness 10000) in paragraph at lines 1130--1130
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Overfull \hbox (23.66713pt too wide) in paragraph at lines 1131--1131
[]|[]\OT1/cmtt/m/n/8 DMatrix out; f.getOutput(out)| 

! LaTeX Error: \verb ended by end of line.

See the LaTeX manual or LaTeX Companion for explanation.
Type  H <return>  for immediate help.
 ...                                              
                                                  
l.1131 ... | & \verb|out = f.getOutput() \\ \hline
                                                  

Overfull \hbox (23.66713pt too wide) in paragraph at lines 1131--1132
[]|[]\OT1/cmtt/m/n/8 out = f.getOutput() \\ \hline| 
[37] (./casadi-users_guide.aux)

Package rerunfilecheck Warning: File `casadi-users_guide.out' has changed.
(rerunfilecheck)                Rerun to get outlines right
(rerunfilecheck)                or use package `bookmark'.


LaTeX Warning: There were undefined references.


LaTeX Warning: Label(s) may have changed. Rerun to get cross-references right.

 )
(\end occurred inside a group at level 1)

### simple group (level 1) entered at line 167 ({)
### bottom level
(see the transcript file for additional information)</usr/share/texlive/texmf-d
ist/fonts/type1/public/amsfonts/cm/cmbx10.pfb></usr/share/texlive/texmf-dist/fo
nts/type1/public/amsfonts/cm/cmbx12.pfb></usr/share/texlive/texmf-dist/fonts/ty
pe1/public/amsfonts/cm/cmex10.pfb></usr/share/texlive/texmf-dist/fonts/type1/pu
blic/amsfonts/cm/cmitt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/
amsfonts/cm/cmmi10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfon
ts/cm/cmmi12.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/
cmmi6.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmmi8.p
fb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr10.pfb></us
r/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr12.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr17.pfb></usr/share/texliv
e/texmf-dist/fonts/type1/public/amsfonts/cm/cmr6.pfb></usr/share/texlive/texmf-
dist/fonts/type1/public/amsfonts/cm/cmr7.pfb></usr/share/texlive/texmf-dist/fon
ts/type1/public/amsfonts/cm/cmr8.pfb></usr/share/texlive/texmf-dist/fonts/type1
/public/amsfonts/cm/cmsl12.pfb></usr/share/texlive/texmf-dist/fonts/type1/publi
c/amsfonts/cm/cmsltt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/am
sfonts/cm/cmsy10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts
/cm/cmsy8.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmt
i10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti12.pf
b></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti8.pfb></usr
/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt10.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt12.pfb></usr/share/texli
ve/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt8.pfb></usr/share/texlive/texm
f-dist/fonts/type1/public/amsfonts/symbols/msbm10.pfb>
Output written on casadi-users_guide.pdf (37 pages, 423587 bytes).
Transcript written on casadi-users_guide.log.
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/users_guide'
make[1]: *** [snippets] Error 1
make: *** [users_guide] Error 2

```
