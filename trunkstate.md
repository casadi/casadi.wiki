The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [34f2a9c45cd7cf4b08364d6c4c5f3bf8197bce0f](https://github.com/casadi/casadi/commit/34f2a9c45cd7cf4b08364d6c4c5f3bf8197bce0f), changelist 1f5ae53, 88217bc, 71e6207, d877b32, 4270ace, 631a3bf, 3299445, e34e124, 858d793, d960cc2, 2c6e518, 52b53a3, 8d22689, b651f16, 50b7871, b3c43d6, 55459b4, dc634e0, 34f2a9c. 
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
DpleSolvers 2 [('slicot', {'linear_solver': 'csparse'}), ('simple', {'linear_solver': 'csparse'})]
DleSolvers 3 [('simple', {'linear_solver': 'csparse'}), ('fixed_smith', {'freq_doubling': False, 'iter': 100}), ('fixed_smith', {'freq_doubling': True, 'iter': 100})]
CleSolvers 1 [('simple', {'linear_solver': 'csparse'})]
LrDpleSolvers 1 [('lifting', {'lrdle_solver_options': {'max_iter': 100, 'tol': 1e-13}, 'form': 'B', 'lrdle_solver': 'smith'})]
LrDleSolvers 2 [('smith', {'max_iter': 100, 'tol': 1e-13}), ('fixed_smith', {'iter': 100})]
<function test_dple_CH at 0x2ae44aa31758>
slow <function test_dple_CH at 0x2ae44aa31758>
<function test_custom2 at 0x2ae44aa317d0>
<function test_dle_small at 0x2ae44aa31848>
<function test_cle_small at 0x2ae44aa318c0>
<function test_dple_small at 0x2ae44aa31938>
<function test_dple_large at 0x2ae44aa319b0>
['control.py', '-v']
2
3
4
with_C True
with_H True
smith
fixed_smith
2
3
4
2
3
4
2
3
4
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
@0 = input[1]
{@1, @2, @3} = horzsplit(@0)
@4 = @3'
@3 = (@3+@4)
@5 = 2
@3 = (@3/@5)
@6 = @1'
@1 = (@1+@6)
@5 = 2
@1 = (@1/@5)
@7 = @2'
@2 = (@2+@7)
@5 = 2
@2 = (@2/@5)
@8 = diagcat(@1, @2)
@9 = diagcat(@3, @8)
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
@11 = input[2]
{@12, @13, @14} = horzsplit(@11)
@15 = diagcat(@12, @13)
@16 = diagcat(@14, @15)
@17 = input[0]
{@18, @19, @20} = horzsplit(@17)
@21 = zeros(5x10, 0 nnz)
@22 = horzcat(@21, @20)
@23 = @22'
@24 = diagcat(@18, @19)
@25 = zeros(10x5, 0 nnz)
@26 = horzcat(@24, @25)
@27 = @26'
@28 = horzcat(@23, @27)
@29 = @28'
@30 = zeros(15x9, 45 nnz)
@30 = (@30+mul(@29, @16))
@31 = zeros(15x9, 45 nnz)
@31 = (@31+mul(@29, @30))
@32 = zeros(15x9, 45 nnz)
@32 = (@32+mul(@29, @31))
@33 = zeros(15x9, 45 nnz)
@33 = (@33+mul(@29, @32))
@34 = zeros(15x9, 45 nnz)
@34 = (@34+mul(@29, @33))
@35 = zeros(15x9, 45 nnz)
@35 = (@35+mul(@29, @34))
@36 = zeros(15x9, 45 nnz)
@36 = (@36+mul(@29, @35))
@37 = zeros(15x9, 45 nnz)
@37 = (@37+mul(@29, @36))
@38 = zeros(15x9, 45 nnz)
@38 = (@38+mul(@29, @37))
@39 = zeros(15x9, 45 nnz)
@39 = (@39+mul(@29, @38))
@40 = zeros(15x9, 45 nnz)
@40 = (@40+mul(@29, @39))
@41 = zeros(15x9, 45 nnz)
@41 = (@41+mul(@29, @40))
@42 = zeros(15x9, 45 nnz)
@42 = (@42+mul(@29, @41))
@43 = zeros(15x9, 45 nnz)
@43 = (@43+mul(@29, @42))
@44 = zeros(15x9, 45 nnz)
@44 = (@44+mul(@29, @43))
@45 = zeros(15x9, 45 nnz)
@45 = (@45+mul(@29, @44))
@46 = zeros(15x9, 45 nnz)
@46 = (@46+mul(@29, @45))
@47 = zeros(15x9, 45 nnz)
@47 = (@47+mul(@29, @46))
@48 = zeros(15x9, 45 nnz)
@48 = (@48+mul(@29, @47))
@49 = zeros(15x9, 45 nnz)
@49 = (@49+mul(@29, @48))
@50 = zeros(15x9, 45 nnz)
@50 = (@50+mul(@29, @49))
@51 = zeros(15x9, 45 nnz)
@51 = (@51+mul(@29, @50))
@52 = zeros(15x9, 45 nnz)
@52 = (@52+mul(@29, @51))
@53 = zeros(15x9, 45 nnz)
@53 = (@53+mul(@29, @52))
@54 = zeros(15x9, 45 nnz)
@54 = (@54+mul(@29, @53))
@55 = zeros(15x9, 45 nnz)
@55 = (@55+mul(@29, @54))
@56 = zeros(15x9, 45 nnz)
@56 = (@56+mul(@29, @55))
@57 = zeros(15x9, 45 nnz)
@57 = (@57+mul(@29, @56))
@58 = zeros(15x9, 45 nnz)
@58 = (@58+mul(@29, @57))
@59 = zeros(15x9, 45 nnz)
@59 = (@59+mul(@29, @58))
@60 = zeros(15x9, 45 nnz)
@60 = (@60+mul(@29, @59))
@61 = zeros(15x9, 45 nnz)
@61 = (@61+mul(@29, @60))
@62 = zeros(15x9, 45 nnz)
@62 = (@62+mul(@29, @61))
@63 = zeros(15x9, 45 nnz)
@63 = (@63+mul(@29, @62))
@64 = zeros(15x9, 45 nnz)
@64 = (@64+mul(@29, @63))
@65 = zeros(15x9, 45 nnz)
@65 = (@65+mul(@29, @64))
@66 = zeros(15x9, 45 nnz)
@66 = (@66+mul(@29, @65))
@67 = zeros(15x9, 45 nnz)
@67 = (@67+mul(@29, @66))
@68 = zeros(15x9, 45 nnz)
@68 = (@68+mul(@29, @67))
@69 = zeros(15x9, 45 nnz)
@69 = (@69+mul(@29, @68))
@70 = zeros(15x9, 45 nnz)
@70 = (@70+mul(@29, @69))
@71 = zeros(15x9, 45 nnz)
@71 = (@71+mul(@29, @70))
@72 = zeros(15x9, 45 nnz)
@72 = (@72+mul(@29, @71))
@73 = zeros(15x9, 45 nnz)
@73 = (@73+mul(@29, @72))
@74 = zeros(15x9, 45 nnz)
@74 = (@74+mul(@29, @73))
@75 = zeros(15x9, 45 nnz)
@75 = (@75+mul(@29, @74))
@76 = zeros(15x9, 45 nnz)
@76 = (@76+mul(@29, @75))
@77 = zeros(15x9, 45 nnz)
@77 = (@77+mul(@29, @76))
@78 = zeros(15x9, 45 nnz)
@78 = (@78+mul(@29, @77))
@79 = zeros(15x9, 45 nnz)
@79 = (@79+mul(@29, @78))
@80 = zeros(15x9, 45 nnz)
@80 = (@80+mul(@29, @79))
@81 = zeros(15x9, 45 nnz)
@81 = (@81+mul(@29, @80))
@82 = zeros(15x9, 45 nnz)
@82 = (@82+mul(@29, @81))
@83 = zeros(15x9, 45 nnz)
@83 = (@83+mul(@29, @82))
@84 = zeros(15x9, 45 nnz)
@84 = (@84+mul(@29, @83))
@85 = zeros(15x9, 45 nnz)
@85 = (@85+mul(@29, @84))
@86 = zeros(15x9, 45 nnz)
@86 = (@86+mul(@29, @85))
@87 = zeros(15x9, 45 nnz)
@87 = (@87+mul(@29, @86))
@88 = zeros(15x9, 45 nnz)
@88 = (@88+mul(@29, @87))
@89 = zeros(15x9, 45 nnz)
@89 = (@89+mul(@29, @88))
@90 = zeros(15x9, 45 nnz)
@90 = (@90+mul(@29, @89))
@91 = zeros(15x9, 45 nnz)
@91 = (@91+mul(@29, @90))
@92 = zeros(15x9, 45 nnz)
@92 = (@92+mul(@29, @91))
@93 = zeros(15x9, 45 nnz)
@93 = (@93+mul(@29, @92))
@94 = zeros(15x9, 45 nnz)
@94 = (@94+mul(@29, @93))
@95 = zeros(15x9, 45 nnz)
@95 = (@95+mul(@29, @94))
@96 = zeros(15x9, 45 nnz)
@96 = (@96+mul(@29, @95))
@97 = zeros(15x9, 45 nnz)
@97 = (@97+mul(@29, @96))
@98 = zeros(15x9, 45 nnz)
@98 = (@98+mul(@29, @97))
@99 = zeros(15x9, 45 nnz)
@99 = (@99+mul(@29, @98))
@100 = zeros(15x9, 45 nnz)
@100 = (@100+mul(@29, @99))
@101 = zeros(15x9, 45 nnz)
@101 = (@101+mul(@29, @100))
@102 = zeros(15x9, 45 nnz)
@102 = (@102+mul(@29, @101))
@103 = zeros(15x9, 45 nnz)
@103 = (@103+mul(@29, @102))
@104 = zeros(15x9, 45 nnz)
@104 = (@104+mul(@29, @103))
@105 = zeros(15x9, 45 nnz)
@105 = (@105+mul(@29, @104))
@106 = zeros(15x9, 45 nnz)
@106 = (@106+mul(@29, @105))
@107 = zeros(15x9, 45 nnz)
@107 = (@107+mul(@29, @106))
@108 = zeros(15x9, 45 nnz)
@108 = (@108+mul(@29, @107))
@109 = zeros(15x9, 45 nnz)
@109 = (@109+mul(@29, @108))
@110 = zeros(15x9, 45 nnz)
@110 = (@110+mul(@29, @109))
@111 = zeros(15x9, 45 nnz)
@111 = (@111+mul(@29, @110))
@112 = zeros(15x9, 45 nnz)
@112 = (@112+mul(@29, @111))
@113 = zeros(15x9, 45 nnz)
@113 = (@113+mul(@29, @112))
@114 = zeros(15x9, 45 nnz)
@114 = (@114+mul(@29, @113))
@115 = zeros(15x9, 45 nnz)
@115 = (@115+mul(@29, @114))
@116 = zeros(15x9, 45 nnz)
@116 = (@116+mul(@29, @115))
@117 = zeros(15x9, 45 nnz)
@117 = (@117+mul(@29, @116))
@118 = zeros(15x9, 45 nnz)
@118 = (@118+mul(@29, @117))
@119 = zeros(15x9, 45 nnz)
@119 = (@119+mul(@29, @118))
@120 = zeros(15x9, 45 nnz)
@120 = (@120+mul(@29, @119))
@121 = zeros(15x9, 45 nnz)
@121 = (@121+mul(@29, @120))
@122 = zeros(15x9, 45 nnz)
@122 = (@122+mul(@29, @121))
@123 = zeros(15x9, 45 nnz)
@123 = (@123+mul(@29, @122))
@124 = zeros(15x9, 45 nnz)
@124 = (@124+mul(@29, @123))
@125 = zeros(15x9, 45 nnz)
@125 = (@125+mul(@29, @124))
@126 = zeros(15x9, 45 nnz)
@126 = (@126+mul(@29, @125))
@127 = zeros(15x9, 45 nnz)
@127 = (@127+mul(@29, @126))
@128 = zeros(15x9, 45 nnz)
@128 = (@128+mul(@29, @127))
@129 = zeros(15x9, 45 nnz)
@129 = (@129+mul(@29, @128))
@130 = horzcat(@16, @30, @31, @32, @33, @34, @35, @36, @37, @38, @39, @40, @41, @42, @43, @44, @45, @46, @47, @48, @49, @50, @51, @52, @53, @54, @55, @56, @57, @58, @59, @60, @61, @62, @63, @64, @65, @66, @67, @68, @69, @70, @71, @72, @73, @74, @75, @76, @77, @78, @79, @80, @81, @82, @83, @84, @85, @86, @87, @88, @89, @90, @91, @92, @93, @94, @95, @96, @97, @98, @99, @100, @101, @102, @103, @104, @105, @106, @107, @108, @109, @110, @111, @112, @113, @114, @115, @116, @117, @118, @119, @120, @121, @122, @123, @124, @125, @126, @127, @128, @129)
@131 = input[3]
{@132, @133, @134} = horzsplit(@131)
@135 = diagcat(@132, @133, @134)
{@136, @137, @138} = horzsplit(@135)
{@139, @140} = horzsplit(@136)
@141 = @139'
@142 = zeros(3x909, 909 nnz)
@142 = (@142+mul(@141, @130))
@143 = zeros(3x909, 909 nnz)
@143 = (@143+mul(@142, @10))
@144 = @130'
@145 = zeros(909x3, 909 nnz)
@145 = (@145+mul(@144, @139))
@146 = zeros(3x3, dense)
@146 = (@146+mul(@143, @145))
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
@147 = @140'
@148 = zeros(1x909, 303 nnz)
@148 = (@148+mul(@147, @130))
@149 = zeros(1x909, 303 nnz)
@149 = (@149+mul(@148, @10))
@150 = @130'
@151 = zeros(909x1, 303 nnz)
@151 = (@151+mul(@150, @140))
@152 = 0
@152 = (@152+mul(@149, @151))
@153 = diagcat(@146, @152)
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
{@154, @155} = horzsplit(@137)
@156 = @154'
@157 = zeros(3x909, 909 nnz)
@157 = (@157+mul(@156, @130))
@158 = zeros(3x909, 909 nnz)
@158 = (@158+mul(@157, @10))
@159 = @130'
@160 = zeros(909x3, 909 nnz)
@160 = (@160+mul(@159, @154))
@161 = zeros(3x3, dense)
@161 = (@161+mul(@158, @160))
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
@162 = @155'
@163 = zeros(1x909, 303 nnz)
@163 = (@163+mul(@162, @130))
@164 = zeros(1x909, 303 nnz)
@164 = (@164+mul(@163, @10))
@165 = @130'
@166 = zeros(909x1, 303 nnz)
@166 = (@166+mul(@165, @155))
@167 = 0
@167 = (@167+mul(@164, @166))
@168 = diagcat(@161, @167)
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
{@169, @170} = horzsplit(@138)
@171 = @169'
@172 = zeros(3x909, 909 nnz)
@172 = (@172+mul(@171, @130))
@173 = zeros(3x909, 909 nnz)
@173 = (@173+mul(@172, @10))
@174 = @130'
@175 = zeros(909x3, 909 nnz)
@175 = (@175+mul(@174, @169))
@176 = zeros(3x3, dense)
@176 = (@176+mul(@173, @175))
@10 = diagcat(@9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9, @9)
@177 = @170'
@178 = zeros(1x909, 303 nnz)
@178 = (@178+mul(@177, @130))
@179 = zeros(1x909, 303 nnz)
@179 = (@179+mul(@178, @10))
@180 = @130'
@181 = zeros(909x1, 303 nnz)
@181 = (@181+mul(@180, @170))
@182 = 0
@182 = (@182+mul(@179, @181))
@183 = diagcat(@176, @182)
@184 = horzcat(@153, @168, @183)
output[0] = @184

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
{'verbose': False, 'gather_stats': False, 'form': 'A', 'inputs_check': True, 'eps_unstable': 0.0001, 'const_dim': True, 'ad_mode': 'automatic', 'error_unstable': False, 'pos_def': False, 'regularity_check': True, 'name': 'unnamed_lifting_lr_dple_solver'}
slicot {'linear_solver': 'csparse'}
(2, 1)
eval [ms]:  0.100135803223
slicot {'linear_solver': 'csparse'}
(3, 1)
eval [ms]:  0.0560283660889
slicot {'linear_solver': 'csparse'}
(4, 1)
eval [ms]:  0.0560283660889
slicot {'linear_solver': 'csparse'}
(8, 1)
eval [ms]:  0.152826309204
slicot {'linear_solver': 'csparse'}
(16, 1)
eval [ms]:  0.645160675049
slicot {'linear_solver': 'csparse'}
(32, 1)
eval [ms]:  2.82597541809
slicot {'linear_solver': 'csparse'}
(2, 2)
eval [ms]:  0.101089477539
slicot {'linear_solver': 'csparse'}
(3, 2)
eval [ms]:  0.0870227813721
slicot {'linear_solver': 'csparse'}
(4, 2)
eval [ms]:  0.0760555267334
slicot {'linear_solver': 'csparse'}
(8, 2)
eval [ms]:  0.221014022827
slicot {'linear_solver': 'csparse'}
(16, 2)
eval [ms]:  0.710010528564
slicot {'linear_solver': 'csparse'}
(32, 2)
eval [ms]:  3.22985649109
slicot {'linear_solver': 'csparse'}
(2, 3)
eval [ms]:  0.0858306884766
slicot {'linear_solver': 'csparse'}
(3, 3)
eval [ms]:  0.0920295715332
slicot {'linear_solver': 'csparse'}
(4, 3)
eval [ms]:  0.105857849121
slicot {'linear_solver': 'csparse'}
(8, 3)
eval [ms]:  0.255823135376
slicot {'linear_solver': 'csparse'}
(16, 3)
eval [ms]:  1.01494789124
slicot {'linear_solver': 'csparse'}
(32, 3)
eval [ms]:  4.71782684326
slicot {'linear_solver': 'csparse'}
(2, 4)
eval [ms]:  0.0901222229004
slicot {'linear_solver': 'csparse'}
(3, 4)
eval [ms]:  0.100135803223
slicot {'linear_solver': 'csparse'}
(4, 4)
eval [ms]:  0.110149383545
slicot {'linear_solver': 'csparse'}
(8, 4)
eval [ms]:  0.338077545166
slicot {'linear_solver': 'csparse'}
(16, 4)
eval [ms]:  1.19090080261
slicot {'linear_solver': 'csparse'}
(32, 4)
eval [ms]:  5.88512420654
slicot {'linear_solver': 'csparse'}
(2, 5)
eval [ms]:  0.0920295715332
slicot {'linear_solver': 'csparse'}
(3, 5)
eval [ms]:  0.108957290649
slicot {'linear_solver': 'csparse'}
(4, 5)
eval [ms]:  0.129222869873
slicot {'linear_solver': 'csparse'}
(8, 5)
eval [ms]:  0.383138656616
slicot {'linear_solver': 'csparse'}
(16, 5)
eval [ms]:  1.54304504395
slicot {'linear_solver': 'csparse'}
(32, 5)
eval [ms]:  6.84595108032
simple {'linear_solver': 'csparse'}
(2, 1)
eval [ms]:  0.0450611114502
simple {'linear_solver': 'csparse'}
(3, 1)
eval [ms]:  0.028133392334
simple {'linear_solver': 'csparse'}
(4, 1)
eval [ms]:  0.0429153442383
simple {'linear_solver': 'csparse'}
(8, 1)
eval [ms]:  0.49901008606
simple {'linear_solver': 'csparse'}
(16, 1)
eval [ms]:  20.5860137939
simple {'linear_solver': 'csparse'}
(32, 1)
eval [ms]:  1184.37194824
simple {'linear_solver': 'csparse'}
(2, 2)
eval [ms]:  0.0410079956055
simple {'linear_solver': 'csparse'}
(3, 2)
eval [ms]:  0.0488758087158
simple {'linear_solver': 'csparse'}
(4, 2)
eval [ms]:  0.0970363616943
simple {'linear_solver': 'csparse'}
(8, 2)
eval [ms]:  1.87301635742
simple {'linear_solver': 'csparse'}
(16, 2)
eval [ms]:  89.791059494
simple {'linear_solver': 'csparse'}
(2, 3)
eval [ms]:  0.0419616699219
simple {'linear_solver': 'csparse'}
(3, 3)
eval [ms]:  0.0629425048828
simple {'linear_solver': 'csparse'}
(4, 3)
eval [ms]:  0.144958496094
simple {'linear_solver': 'csparse'}
(8, 3)
eval [ms]:  3.12900543213
simple {'linear_solver': 'csparse'}
(2, 4)
eval [ms]:  0.0510215759277
simple {'linear_solver': 'csparse'}
(3, 4)
eval [ms]:  0.0851154327393
simple {'linear_solver': 'csparse'}
(4, 4)
eval [ms]:  0.193119049072
simple {'linear_solver': 'csparse'}
(8, 4)
eval [ms]:  4.38809394836
simple {'linear_solver': 'csparse'}
(2, 5)
eval [ms]:  0.0450611114502
simple {'linear_solver': 'csparse'}
(3, 5)
eval [ms]:  0.0951290130615
simple {'linear_solver': 'csparse'}
(4, 5)
eval [ms]:  0.224828720093
simple {'linear_solver': 'csparse'}
(8, 5)
eval [ms]:  5.7520866394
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

CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver fixed_smith is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver smith is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver csparse is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver slicot is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
test_cle_small (__main__.ControlTests) ... ok
test_custom2 (__main__.ControlTests) ... ok
test_dle_small (__main__.ControlTests) ... ok
test_dple_CH (__main__.ControlTests) ... FAIL
test_dple_large (__main__.ControlTests) ... ok
test_dple_small (__main__.ControlTests) ... ok
test_slicot_periodic_schur (__main__.ControlTests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'

======================================================================
FAIL: test_dple_CH (__main__.ControlTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "control.py", line 367, in test_dple_CH
    raise e
AssertionError: In : : output(0) evaluation error.
 
[[6.70091, 9.47339, 3.90753, 00, 34.8877, 34.3314, 7.79736, 00, 34.5908, 19.6438, 12.8604, 00], 
 [9.47339, 15.0486, 5.20875, 00, 34.3314, 36.8659, 8.26694, 00, 19.6438, 11.7531, 9.0757, 00], 
 [3.90753, 5.20875, 2.37293, 00, 7.79736, 8.26694, 2.24716, 00, 12.8604, 9.0757, 10.7261, 00], 
 [00, 00, 00, 9.38564, 00, 00, 00, 11.0222, 00, 00, 00, 34.1976]] <->
 
[[4.44566, 7.82592, 2.30851, 00, 20.6778, 25.038, 6.12336, 00, 10.3587, 7.71379, 9.18342, 00], 
 [7.82592, 13.8326, 4.04905, 00, 25.038, 30.4208, 7.44841, 00, 7.71379, 5.86643, 7.30773, 00], 
 [2.30851, 4.04905, 1.22119, 00, 6.12336, 7.44841, 1.83294, 00, 9.18342, 7.30773, 10.0013, 00], 
 [00, 00, 00, 9.03361, 00, 00, 00, 8.27972, 00, 00, 00, 11.5592]]
 [digits=9] at elem(0,0):  6.7009108007004166e+00 <-> 4.4456572233121223e+00  scaled by 1

----------------------------------------------------------------------
Ran 7 tests in 28.034s

FAILED (failures=1, skipped=1)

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
