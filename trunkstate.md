The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [077ef5d0c11566c99f1fdaccf9b5c1b086cf53c0](https://github.com/casadi/casadi/commit/077ef5d0c11566c99f1fdaccf9b5c1b086cf53c0), changelist 6cb61e0, 5221a3d, 0a94058, 2bb7325, 35885a2, d0cfc3a, 077ef5d. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
In python, control.py failed:
==============================
returncode:  1
DpleSolvers 7 [('slicot', {'linear_solver': 'csparse'}), ('simple', {'linear_solver': 'csparse'}), ('condensing.simple', {'target_options': {'linear_solver': 'csparse'}}), ('condensing.dple.slicot', {'target_options': {'linear_solver': 'csparse'}}), ('lrdple.lifting.dle.dple.slicot', {'target_options': {'linear_solver': 'csparse'}}), ('lifting.dple.slicot', {'target_options': {'linear_solver': 'csparse'}}), ('lifting', {'dle_solver': 'dple.slicot', 'dle_solver_options': {'target_options': {'linear_solver': 'csparse'}}, 'form': 'B'})]
DleSolvers 3 [('simple', {'linear_solver': 'csparse'}), ('lrdle.smith', {'target_options': {'max_iter': 100, 'tol': 1e-13}}), ('lrdle.fixed_smith', {'target_options': {'iter': 100}})]
CleSolvers 1 [('simple', {'linear_solver': 'csparse'})]
LrDpleSolvers 5 [('lifting', {'lrdle_solver_options': {'max_iter': 100, 'tol': 1e-13}, 'form': 'B', 'lrdle_solver': 'smith'}), ('lifting.smith', {'target_options': {'max_iter': 100, 'tol': 1e-13}}), ('dple.slicot', {'target_options': {'linear_solver': 'csparse'}}), ('dple.lrdple.lifting', {'target_options': {'lrdle_solver_options': {'max_iter': 100, 'tol': 1e-13}, 'lrdle_solver': 'smith'}}), ('dple.lrdple.lifting.smith', {'target_options': {'max_iter': 100, 'tol': 1e-13}})]
LrDleSolvers 4 [('smith', {'max_iter': 100, 'tol': 1e-13}), ('fixed_smith', {'iter': 100}), ('dle.simple', {'target_options': {'linear_solver': 'csparse'}}), ('dle.lrdle.smith', {'target_options': {'max_iter': 100, 'tol': 1e-13}})]
<function test_dple_CH at 0x2b1cf4987320>
slow <function test_dple_CH at 0x2b1cf4987320>
<function test_custom2 at 0x2b1cf4987398>
<function test_dle_small at 0x2b1cf4987410>
<function test_cle_small at 0x2b1cf4987488>
<function test_dple_small at 0x2b1cf4987500>
<function test_dple_large at 0x2b1cf4987578>
['control.py', '-v']
2
3
4
with_C True
with_H True
smith
fixed_smith
dle.simple
This is DleSolversimple
2
This is DleSolversimple
with_C True
with_H True
Vs_ ['3-by-3 (dense)', '3-by-3 (dense)', '3-by-3 (dense)']
***.
***.
***.
...*
***.
***.
***.
...*
***.
***.
***.
...*
f  Inputs (LR_DPLEInput: 4):
  0. (LR_DPLE_A aka 'a')   5-by-15 (dense)
  1. (LR_DPLE_V aka 'v')   3-by-9 (dense)
  2. (LR_DPLE_C aka 'c')   5-by-9 (dense)
  3. (LR_DPLE_H aka 'h')   5-by-12 (dense)
 Output: 4-by-12 (30/48 nz)
@0 = input[0]
{@1, @2, @3} = horzsplit(@0)
@4 = zeros(5x10, 0 nnz)
@5 = horzcat(@4, @3)
@6 = @5'
@7 = diagcat(@1, @2)
@8 = zeros(10x5, 0 nnz)
@9 = horzcat(@7, @8)
@10 = @9'
@11 = horzcat(@6, @10)
@12 = input[2]
{@13, @14, @15} = horzsplit(@12)
@16 = diagcat(@13, @14)
@17 = diagcat(@15, @16)
@18 = zeros(15x9, 45 nnz)
@18 = (@18+mul(@11', @17))
@19 = zeros(15x9, 45 nnz)
@19 = (@19+mul(@11', @18))
@20 = zeros(15x9, 45 nnz)
@20 = (@20+mul(@11', @19))
@21 = zeros(15x9, 45 nnz)
@21 = (@21+mul(@11', @20))
@22 = zeros(15x9, 45 nnz)
@22 = (@22+mul(@11', @21))
@23 = zeros(15x9, 45 nnz)
@23 = (@23+mul(@11', @22))
@24 = zeros(15x9, 45 nnz)
@24 = (@24+mul(@11', @23))
@25 = zeros(15x9, 45 nnz)
@25 = (@25+mul(@11', @24))
@26 = zeros(15x9, 45 nnz)
@26 = (@26+mul(@11', @25))
@27 = zeros(15x9, 45 nnz)
@27 = (@27+mul(@11', @26))
@28 = zeros(15x9, 45 nnz)
@28 = (@28+mul(@11', @27))
@29 = zeros(15x9, 45 nnz)
@29 = (@29+mul(@11', @28))
@30 = zeros(15x9, 45 nnz)
@30 = (@30+mul(@11', @29))
@31 = zeros(15x9, 45 nnz)
@31 = (@31+mul(@11', @30))
@32 = zeros(15x9, 45 nnz)
@32 = (@32+mul(@11', @31))
@33 = zeros(15x9, 45 nnz)
@33 = (@33+mul(@11', @32))
@34 = zeros(15x9, 45 nnz)
@34 = (@34+mul(@11', @33))
@35 = zeros(15x9, 45 nnz)
@35 = (@35+mul(@11', @34))
@36 = zeros(15x9, 45 nnz)
@36 = (@36+mul(@11', @35))
@37 = zeros(15x9, 45 nnz)
@37 = (@37+mul(@11', @36))
@38 = zeros(15x9, 45 nnz)
@38 = (@38+mul(@11', @37))
@39 = zeros(15x9, 45 nnz)
@39 = (@39+mul(@11', @38))
@40 = zeros(15x9, 45 nnz)
@40 = (@40+mul(@11', @39))
@41 = zeros(15x9, 45 nnz)
@41 = (@41+mul(@11', @40))
@42 = zeros(15x9, 45 nnz)
@42 = (@42+mul(@11', @41))
@43 = zeros(15x9, 45 nnz)
@43 = (@43+mul(@11', @42))
@44 = zeros(15x9, 45 nnz)
@44 = (@44+mul(@11', @43))
@45 = zeros(15x9, 45 nnz)
@45 = (@45+mul(@11', @44))
@46 = zeros(15x9, 45 nnz)
@46 = (@46+mul(@11', @45))
@47 = zeros(15x9, 45 nnz)
@47 = (@47+mul(@11', @46))
@48 = zeros(15x9, 45 nnz)
@48 = (@48+mul(@11', @47))
@49 = zeros(15x9, 45 nnz)
@49 = (@49+mul(@11', @48))
@50 = zeros(15x9, 45 nnz)
@50 = (@50+mul(@11', @49))
@51 = zeros(15x9, 45 nnz)
@51 = (@51+mul(@11', @50))
@52 = zeros(15x9, 45 nnz)
@52 = (@52+mul(@11', @51))
@53 = zeros(15x9, 45 nnz)
@53 = (@53+mul(@11', @52))
@54 = zeros(15x9, 45 nnz)
@54 = (@54+mul(@11', @53))
@55 = zeros(15x9, 45 nnz)
@55 = (@55+mul(@11', @54))
@56 = zeros(15x9, 45 nnz)
@56 = (@56+mul(@11', @55))
@57 = zeros(15x9, 45 nnz)
@57 = (@57+mul(@11', @56))
@58 = zeros(15x9, 45 nnz)
@58 = (@58+mul(@11', @57))
@59 = zeros(15x9, 45 nnz)
@59 = (@59+mul(@11', @58))
@60 = zeros(15x9, 45 nnz)
@60 = (@60+mul(@11', @59))
@61 = zeros(15x9, 45 nnz)
@61 = (@61+mul(@11', @60))
@62 = zeros(15x9, 45 nnz)
@62 = (@62+mul(@11', @61))
@63 = zeros(15x9, 45 nnz)
@63 = (@63+mul(@11', @62))
@64 = zeros(15x9, 45 nnz)
@64 = (@64+mul(@11', @63))
@65 = zeros(15x9, 45 nnz)
@65 = (@65+mul(@11', @64))
@66 = zeros(15x9, 45 nnz)
@66 = (@66+mul(@11', @65))
@67 = zeros(15x9, 45 nnz)
@67 = (@67+mul(@11', @66))
@68 = zeros(15x9, 45 nnz)
@68 = (@68+mul(@11', @67))
@69 = zeros(15x9, 45 nnz)
@69 = (@69+mul(@11', @68))
@70 = zeros(15x9, 45 nnz)
@70 = (@70+mul(@11', @69))
@71 = zeros(15x9, 45 nnz)
@71 = (@71+mul(@11', @70))
@72 = zeros(15x9, 45 nnz)
@72 = (@72+mul(@11', @71))
@73 = zeros(15x9, 45 nnz)
@73 = (@73+mul(@11', @72))
@74 = zeros(15x9, 45 nnz)
@74 = (@74+mul(@11', @73))
@75 = zeros(15x9, 45 nnz)
@75 = (@75+mul(@11', @74))
@76 = zeros(15x9, 45 nnz)
@76 = (@76+mul(@11', @75))
@77 = zeros(15x9, 45 nnz)
@77 = (@77+mul(@11', @76))
@78 = zeros(15x9, 45 nnz)
@78 = (@78+mul(@11', @77))
@79 = zeros(15x9, 45 nnz)
@79 = (@79+mul(@11', @78))
@80 = zeros(15x9, 45 nnz)
@80 = (@80+mul(@11', @79))
@81 = zeros(15x9, 45 nnz)
@81 = (@81+mul(@11', @80))
@82 = zeros(15x9, 45 nnz)
@82 = (@82+mul(@11', @81))
@83 = zeros(15x9, 45 nnz)
@83 = (@83+mul(@11', @82))
@84 = zeros(15x9, 45 nnz)
@84 = (@84+mul(@11', @83))
@85 = zeros(15x9, 45 nnz)
@85 = (@85+mul(@11', @84))
@86 = zeros(15x9, 45 nnz)
@86 = (@86+mul(@11', @85))
@87 = zeros(15x9, 45 nnz)
@87 = (@87+mul(@11', @86))
@88 = zeros(15x9, 45 nnz)
@88 = (@88+mul(@11', @87))
@89 = zeros(15x9, 45 nnz)
@89 = (@89+mul(@11', @88))
@90 = zeros(15x9, 45 nnz)
@90 = (@90+mul(@11', @89))
@91 = zeros(15x9, 45 nnz)
@91 = (@91+mul(@11', @90))
@92 = zeros(15x9, 45 nnz)
@92 = (@92+mul(@11', @91))
@93 = zeros(15x9, 45 nnz)
@93 = (@93+mul(@11', @92))
@94 = zeros(15x9, 45 nnz)
@94 = (@94+mul(@11', @93))
@95 = zeros(15x9, 45 nnz)
@95 = (@95+mul(@11', @94))
@96 = zeros(15x9, 45 nnz)
@96 = (@96+mul(@11', @95))
@97 = zeros(15x9, 45 nnz)
@97 = (@97+mul(@11', @96))
@98 = zeros(15x9, 45 nnz)
@98 = (@98+mul(@11', @97))
@99 = zeros(15x9, 45 nnz)
@99 = (@99+mul(@11', @98))
@100 = zeros(15x9, 45 nnz)
@100 = (@100+mul(@11', @99))
@101 = zeros(15x9, 45 nnz)
@101 = (@101+mul(@11', @100))
@102 = zeros(15x9, 45 nnz)
@102 = (@102+mul(@11', @101))
@103 = zeros(15x9, 45 nnz)
@103 = (@103+mul(@11', @102))
@104 = zeros(15x9, 45 nnz)
@104 = (@104+mul(@11', @103))
@105 = zeros(15x9, 45 nnz)
@105 = (@105+mul(@11', @104))
@106 = zeros(15x9, 45 nnz)
@106 = (@106+mul(@11', @105))
@107 = zeros(15x9, 45 nnz)
@107 = (@107+mul(@11', @106))
@108 = zeros(15x9, 45 nnz)
@108 = (@108+mul(@11', @107))
@109 = zeros(15x9, 45 nnz)
@109 = (@109+mul(@11', @108))
@110 = zeros(15x9, 45 nnz)
@110 = (@110+mul(@11', @109))
@111 = zeros(15x9, 45 nnz)
@111 = (@111+mul(@11', @110))
@112 = zeros(15x9, 45 nnz)
@112 = (@112+mul(@11', @111))
@113 = zeros(15x9, 45 nnz)
@113 = (@113+mul(@11', @112))
@114 = zeros(15x9, 45 nnz)
@114 = (@114+mul(@11', @113))
@115 = zeros(15x9, 45 nnz)
@115 = (@115+mul(@11', @114))
@116 = zeros(15x9, 45 nnz)
@116 = (@116+mul(@11', @115))
@117 = zeros(15x9, 45 nnz)
@117 = (@117+mul(@11', @116))
@118 = horzcat(@17, @18, @19, @20, @21, @22, @23, @24, @25, @26, @27, @28, @29, @30, @31, @32, @33, @34, @35, @36, @37, @38, @39, @40, @41, @42, @43, @44, @45, @46, @47, @48, @49, @50, @51, @52, @53, @54, @55, @56, @57, @58, @59, @60, @61, @62, @63, @64, @65, @66, @67, @68, @69, @70, @71, @72, @73, @74, @75, @76, @77, @78, @79, @80, @81, @82, @83, @84, @85, @86, @87, @88, @89, @90, @91, @92, @93, @94, @95, @96, @97, @98, @99, @100, @101, @102, @103, @104, @105, @106, @107, @108, @109, @110, @111, @112, @113, @114, @115, @116, @117)
@119 = input[3]
{@120, @121, @122} = horzsplit(@119)
@123 = diagcat(@120, @121, @122)
{@124, @125, @126} = horzsplit(@123)
{@127, @128} = horzsplit(@124)
@129 = zeros(909x3, 909 nnz)
@129 = (@129+mul(@118', @127))
@130 = input[1]
{@131, @132, @133} = horzsplit(@130)
@134 = @133'
@133 = (@133+@134)
@135 = 2
@133 = (@133/@135)
@136 = @131'
@131 = (@131+@136)
@135 = 2
@131 = (@131/@135)
@137 = @132'
@132 = (@132+@137)
@135 = 2
@132 = (@132/@135)
@138 = diagcat(@131, @132)
@139 = diagcat(@133, @138)
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@141 = zeros(3x909, 909 nnz)
@141 = (@141+mul(@127', @118))
@142 = @141'
@143 = zeros(3x909, 909 nnz)
@143 = (@143+mul(@142', @140))
@144 = @143'
@145 = zeros(3x3, dense)
@145 = (@145+mul(@144', @129))
@146 = zeros(909x1, 303 nnz)
@146 = (@146+mul(@118', @128))
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@147 = zeros(1x909, 303 nnz)
@147 = (@147+mul(@128', @118))
@148 = @147'
@149 = zeros(1x909, 303 nnz)
@149 = (@149+mul(@148', @140))
@150 = @149'
@151 = 0
@151 = (@151+mul(@150', @146))
@152 = diagcat(@145, @151)
{@153, @154} = horzsplit(@125)
@155 = zeros(909x3, 909 nnz)
@155 = (@155+mul(@118', @153))
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@156 = zeros(3x909, 909 nnz)
@156 = (@156+mul(@153', @118))
@157 = @156'
@158 = zeros(3x909, 909 nnz)
@158 = (@158+mul(@157', @140))
@159 = @158'
@160 = zeros(3x3, dense)
@160 = (@160+mul(@159', @155))
@161 = zeros(909x1, 303 nnz)
@161 = (@161+mul(@118', @154))
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@162 = zeros(1x909, 303 nnz)
@162 = (@162+mul(@154', @118))
@163 = @162'
@164 = zeros(1x909, 303 nnz)
@164 = (@164+mul(@163', @140))
@165 = @164'
@166 = 0
@166 = (@166+mul(@165', @161))
@167 = diagcat(@160, @166)
{@168, @169} = horzsplit(@126)
@170 = zeros(909x3, 909 nnz)
@170 = (@170+mul(@118', @168))
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@171 = zeros(3x909, 909 nnz)
@171 = (@171+mul(@168', @118))
@172 = @171'
@173 = zeros(3x909, 909 nnz)
@173 = (@173+mul(@172', @140))
@174 = @173'
@175 = zeros(3x3, dense)
@175 = (@175+mul(@174', @170))
@176 = zeros(909x1, 303 nnz)
@176 = (@176+mul(@118', @169))
@140 = diagcat(@139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139, @139)
@177 = zeros(1x909, 303 nnz)
@177 = (@177+mul(@169', @118))
@178 = @177'
@179 = zeros(1x909, 303 nnz)
@179 = (@179+mul(@178', @140))
@180 = @179'
@181 = 0
@181 = (@181+mul(@180', @176))
@182 = diagcat(@175, @181)
@183 = horzcat(@152, @167, @182)
output[0] = @183

Af

[[00, 00, 00, 00, 00, 00, 00, 00, 00, 00, -0.424328, -0.361489, -0.149126, -0.0133991, 0.278327], 
 [00, 00, 00, 00, 00, 00, 00, 00, 00, 00, 0.459754, -0.0856349, 0.187052, 0.0945965, -0.522552], 
 [00, 00, 00, 00, 00, 00, 00, 00, 00, 00, 0.308111, 0.413862, -0.0913121, 0.265389, 0.0591136], 
 [00, 00, 00, 00, 00, 00, 00, 00, 00, 00, -0.112429, -0.0131878, -0.0746176, -0.322752, -0.333462], 
 [00, 00, 00, 00, 00, 00, 00, 00, 00, 00, 0.158735, 0.80348, 0.274116, 0.306527, 1.02246], 
 [0.71822, 0.576382, 0.350615, -0.00393533, 0.218823, 00, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [0.327995, 0.0348374, 0.171501, 0.378352, 0.325108, 00, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [-1.19313, -0.494637, -0.186407, 0.082099, -0.426903, 00, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [0.423103, 0.102928, -0.202912, -0.440572, -0.0783253, 00, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [0.107166, 0.0570904, 0.240649, 0.398813, 0.303504, 00, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, 0.312114, 0.805818, -0.391766, 0.338242, 0.512431, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, 0.0361936, -0.284352, -0.116854, -0.0451208, 0.0876031, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, -0.218425, -0.301421, -0.137416, -0.276849, 0.145863, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, -0.43107, -0.38082, 0.718711, -0.302303, -0.44966, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, 0.616907, 0.54095, -0.166616, 0.613344, -0.220639, 00, 00, 00, 00, 00]]
[array([-0.02876352,  0.18593602,  0.15835449,  0.04867829,  0.0653766 ]), array([ 0.02249609, -0.18217925, -0.17603292, -0.15146262, -0.14541791]), array([ 0.17960653,  0.17278883,  0.04671134, -0.10625517, -0.19441937])]
[ -2.97947862e-01+0.01338093j  -2.97947862e-01-0.01338093j
  -1.64691867e-03+0.j           7.21287450e-10+0.j           1.21375333e-02+0.j        ]
[ -1.72402231e-02+0.26237797j  -1.72402231e-02-0.26237797j
  -2.14670164e-02+0.j           4.39187387e-10+0.j           1.96752085e-03+0.j        ]
[ -1.72402231e-02+0.26237797j  -1.72402231e-02-0.26237797j
  -2.14670164e-02+0.j           4.39187603e-10+0.j           1.96752085e-03+0.j        ]
[ -2.97947862e-01+0.01338093j  -2.97947862e-01-0.01338093j
   1.21375333e-02+0.j          -1.64691867e-03+0.j           7.21287223e-10+0.j        ]
lifting {'lrdle_solver_options': {'max_iter': 100, 'tol': 1e-13}, 'form': 'B', 'lrdle_solver': 'smith'}
c [Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense]
{'verbose': False, 'gather_stats': False, 'form': 'A', 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'error_unstable': False, 'target': True, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_lifting_lr_dple_solver'}
heredsfsdf
***.***.***.
***.***.***.
***.***.***.
...*...*...*
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
..........*****
..........*****
..........*****
..........*****
..........*****
*****..........
*****..........
*****..........
*****..........
*****..........
[MX(horzsplit(Vs){0}), MX(horzsplit(Vs){1}), MX(horzsplit(Vs){2})]
here
***......
***......
***......
...***...
...***...
...***...
......***
......***
......***
C:MX(diagcat(diagcat(horzsplit(Cs){1}, horzsplit(Cs){0}), horzsplit(Cs){2}))
lifting.smith {'target_options': {'max_iter': 100, 'tol': 1e-13}}
c [Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense]
{'verbose': False, 'gather_stats': False, 'form': 'A', 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'error_unstable': False, 'lrdle_solver': 'smith', 'target': False, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_lifting_lr_dple_solver'}
heredsfsdf
***.***.***.
***.***.***.
***.***.***.
...*...*...*
..........*****
..........*****
..........*****
..........*****
..........*****
*****..........
*****..........
*****..........
*****..........
*****..........
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
[MX(horzsplit(Vs){0}), MX(horzsplit(Vs){1}), MX(horzsplit(Vs){2})]
here
***......
***......
***......
...***...
...***...
...***...
......***
......***
......***
C:MX(diagcat(horzsplit(Cs){2}, diagcat(horzsplit(Cs){0}, horzsplit(Cs){1})))
dple.slicot {'target_options': {'linear_solver': 'csparse'}}
c [Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense]
{'verbose': False, 'gather_stats': False, 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'dple_solver': 'slicot', 'error_unstable': False, 'target': False, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_dple_to_lr_dple'}
***.***.***.
***.***.***.
***.***.***.
...*...*...*
dple.lrdple.lifting {'target_options': {'lrdle_solver_options': {'max_iter': 100, 'tol': 1e-13}, 'lrdle_solver': 'smith'}}
c [Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense]
{'verbose': False, 'gather_stats': False, 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'dple_solver': 'lrdple.lifting', 'error_unstable': False, 'target': False, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_dple_to_lr_dple'}
***.***.***.
***.***.***.
***.***.***.
...*...*...*
adaptor here
heredsfsdf
***************
***************
***************
***************
***************
..........*****
..........*****
..........*****
..........*****
..........*****
*****..........
*****..........
*****..........
*****..........
*****..........
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
[MX(horzsplit(Vs){0}), MX(horzsplit(Vs){1}), MX(horzsplit(Vs){2})]
here
*****..........
*****..........
*****..........
*****..........
*****..........
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
..........*****
..........*****
..........*****
..........*****
..........*****
C:MX(diagcat(horzsplit(Cs){2}, diagcat(horzsplit(Cs){0}, horzsplit(Cs){1})))
dple.lrdple.lifting.smith {'target_options': {'max_iter': 100, 'tol': 1e-13}}
c [Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense, Compressed Column Storage: 5x3, dense]
{'verbose': False, 'gather_stats': False, 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'dple_solver': 'lrdple.lifting.smith', 'error_unstable': False, 'target': False, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_dple_to_lr_dple'}
***.***.***.
***.***.***.
***.***.***.
...*...*...*
adaptor here
heredsfsdf
***************
***************
***************
***************
***************
..........*****
..........*****
..........*****
..........*****
..........*****
*****..........
*****..........
*****..........
*****..........
*****..........
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
[MX(horzsplit(Vs){0}), MX(horzsplit(Vs){1}), MX(horzsplit(Vs){2})]
here
*****..........
*****..........
*****..........
*****..........
*****..........
.....*****.....
.....*****.....
.....*****.....
.....*****.....
.....*****.....
..........*****
..........*****
..........*****
..........*****
..........*****
C:MX(diagcat(horzsplit(Cs){2}, diagcat(horzsplit(Cs){0}, horzsplit(Cs){1})))
(2, 1)
eval [ms]:  0.0689029693604
(3, 1)
eval [ms]:  0.0569820404053
(4, 1)
eval [ms]:  0.0572204589844
(8, 1)
eval [ms]:  0.132083892822
(16, 1)
eval [ms]:  0.452041625977
(32, 1)
eval [ms]:  1.92904472351
(2, 2)
eval [ms]:  0.0898838043213
(3, 2)
eval [ms]:  0.111103057861
(4, 2)
eval [ms]:  0.0832080841064
(8, 2)
eval [ms]:  0.225067138672
(16, 2)
eval [ms]:  0.78296661377
(32, 2)
eval [ms]:  3.54409217834
(2, 3)
eval [ms]:  0.0960826873779
(3, 3)
eval [ms]:  0.117063522339
(4, 3)
eval [ms]:  0.0960826873779
(8, 3)
eval [ms]:  0.258207321167
(16, 3)
eval [ms]:  1.10602378845
(32, 3)
eval [ms]:  5.04612922668
(2, 4)
eval [ms]:  0.0970363616943
(3, 4)
eval [ms]:  0.118970870972
(4, 4)
eval [ms]:  0.104904174805
(8, 4)
eval [ms]:  0.31304359436
(16, 4)
eval [ms]:  1.3701915741
(32, 4)
eval [ms]:  6.81686401367
(2, 5)
eval [ms]:  0.101089477539
(3, 5)
eval [ms]:  0.126123428345
(4, 5)
eval [ms]:  0.114917755127
(8, 5)
eval [ms]:  0.382900238037
(16, 5)
eval [ms]:  1.64294242859
(32, 5)
eval [ms]:  7.78198242188
(2, 1)
This is DleSolverdple.slicot
slicot {'linear_solver': 'csparse'}
(2, 1)
slicot {'linear_solver': 'csparse'}
(3, 1)
slicot {'linear_solver': 'csparse'}
(2, 2)
slicot {'linear_solver': 'csparse'}
(3, 2)
slicot {'linear_solver': 'csparse'}
(2, 3)
slicot {'linear_solver': 'csparse'}
(3, 3)
slicot {'linear_solver': 'csparse'}
(2, 4)
slicot {'linear_solver': 'csparse'}
(3, 4)
simple {'linear_solver': 'csparse'}
(2, 1)
simple {'linear_solver': 'csparse'}
(3, 1)
simple {'linear_solver': 'csparse'}
(2, 2)
simple {'linear_solver': 'csparse'}
(3, 2)
simple {'linear_solver': 'csparse'}
(2, 3)
simple {'linear_solver': 'csparse'}
(3, 3)
simple {'linear_solver': 'csparse'}
(2, 4)
simple {'linear_solver': 'csparse'}
(3, 4)
condensing.simple {'target_options': {'linear_solver': 'csparse'}}
(2, 1)
This is DleSolversimple

CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lrdle is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver fixed_smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver simple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dle is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lrdle is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lifting is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lifting is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lrdple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lifting is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver slicot is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver simple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver condensing is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver slicot is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lrdple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lifting is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dle is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver slicot is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver dple is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver slicot is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver lifting is already in use. Ignored." issued  on line 108 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
test_cle_small (__main__.ControlTests) ... ok
test_custom2 (__main__.ControlTests) ... ERROR
test_dle_small (__main__.ControlTests) ... ERROR
test_dple_CH (__main__.ControlTests) ... ok
test_dple_large (__main__.ControlTests) ... ERROR
test_dple_small (__main__.ControlTests) ... ERROR
test_slicot_periodic_schur (__main__.ControlTests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'

======================================================================
ERROR: test_custom2 (__main__.ControlTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "control.py", line 405, in test_custom2
    g.init()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 1276, in init
    return _casadi_core.SharedObject_init(self, *args)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/shared_object.cpp" failed. 
Please notify the CasADi developers.


======================================================================
ERROR: test_dle_small (__main__.ControlTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "control.py", line 444, in test_dle_small
    solver.setOption(options)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 1992, in setOption
    return _casadi_core.OptionsFunctionality_setOption(self, *args)
RuntimeError: The assertion "!isNull()" on line 110 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/shared_object.cpp" failed. 
Please notify the CasADi developers.


======================================================================
ERROR: test_dple_large (__main__.ControlTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "control.py", line 625, in test_dple_large
    solver.init()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 1276, in init
    return _casadi_core.SharedObject_init(self, *args)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/shared_object.cpp" failed. 
Please notify the CasADi developers.


======================================================================
ERROR: test_dple_small (__main__.ControlTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "control.py", line 555, in test_dple_small
    solver.init()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 1276, in init
    return _casadi_core.SharedObject_init(self, *args)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/shared_object.cpp" failed. 
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 7 tests in 90.150s

FAILED (errors=4, skipped=1)

==============================
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 1 fails.
make: *** [unittests_py] Error 1

```
