5.5.6～5.5.9 桩距小于和等于 6 倍桩径的群桩基础，在工作荷载下的沉降计算方法，目前有两大类。一类是按实体深基础计算模型，采用弹性半空间表面荷载下 Boussinesq 应力解计算附加应力，用分层总和法计算沉降；另一类是以半无限弹性体内部集中力作用下的Mindlin 解为基础计算沉降。后者主要分为两种，一种是 Poulos 提出的相互作用因子法；第二种是 Geddes 对 Mindlin 公式积分而导出集中力作用于弹性半空间内部的应力解，按叠加原理，求得群桩桩端平面下各单桩附加应力和，按分层总和法计算群桩沉降。

上述方法存在如下缺陷：（1）实体深基础法，其附加应力按 Boussinesq 解计算与实际不符（计算应力偏大），且实体深基础模型不能反映桩的长径比、距径比等的影响；（2）相互作用因子法不能反映压缩层范围内土的成层性；（3）Geddes 应力叠加—分层总和法对于大桩群不能手算，且要求假定侧阻力分布，并给出桩端荷载分担比。针对以上问题，本规范给出等效作用分层总和法。

1 运用弹性半无限体内作用力的 Mindlin 位移解，基于桩、土位移协调条件，略去桩身弹性压缩，给出匀质土中不同距径比、长径比、桩数、基础长宽比条件下刚性承台群桩的沉降数值解：

$$
w _ { M } = \frac { \overline { { Q } } } { E _ { s } d } \overline { { w } } _ { M }\tag{5.5-1}
$$

式中 $\overline { { Q } }$ —群桩中各桩的平均荷载；

$E _ { s }$ —均质土的压缩模量；

$d$ —桩径；

w<sub>M</sub> —Mindlin 解群桩沉降系数，随群桩的距径比、长径比、桩数、基础长宽比而变。

2 运用弹性半无限体表面均布荷载下的 Boussinesq 解，不计实体深基础侧阻力和应力扩散，求得实体深基础的沉降：

$$
w _ { B } = \frac { P } { a E _ { s } } \overline { { w } } _ { B }\tag{5.5-2}
$$

式中

$$
\overline { { { w } } } _ { B } = \frac { 1 } { 4 \pi } [ \mathrm { l n } \frac { \sqrt { 1 + m ^ { 2 } } + m } { \sqrt { 1 + m ^ { 2 } } - m } + m \mathrm { l n } \frac { \sqrt { 1 + m ^ { 2 } } + 1 } { \sqrt { 1 + m ^ { 2 } } - 1 } ]\tag{5.5-3}
$$

m—矩形基础的长宽比； $m = a / b$ ；

P—矩形基础上的均布荷载之和。

由于数据过多，为便于分析应用，当 m≤15 时，式（5.5-3）经统计分析后简化为

$$
w _ { B } = ( m + 0 . 6 3 3 6 ) / ( 1 . 1 9 5 1 m + 4 . 6 2 7 5 )\tag{5.5-4}
$$

由此引起的误差在 2.1%以内。

3 两种沉降解之比：

相同基础平面尺寸条件下，对于按不同几何参数刚性承台群桩 Mindlin位移解沉降计算值 $w _ { M }$ 与不考虑群桩侧面剪应力和应力不扩散实体深基础 Boussinesq 解沉降计算值 $w _ { B } \stackrel { \_ } { - }$ 者之比为等效沉降系数 $\psi _ { e }$ 。按实体深基础 Boussinesq 解分层总和法计算沉降 $w _ { B }$ ，乘以等效沉降系数 $\psi _ { e }$ ，实质上纳入了按 Mindlin 位移解计算桩基础沉降时，附加应力及桩群几何参数的影响，称此为等效作用分层总和法。

$$
\psi _ { e } = \frac { w _ { M } } { w _ { B } } = \frac { \displaystyle \frac { \overline { { { Q } } } } { E _ { s } \cdot d } \cdot \overline { { { w } } } _ { { u } } } { \displaystyle \frac { n _ { a } \cdot n _ { b } \cdot \overline { { { Q } } } \cdot \overline { { { w } } } _ { { s } } } { a \cdot E _ { s } } } = \frac { \overline { { { w } } } _ { { u } } } { \overline { { { w } } } _ { { s } } } \cdot \frac { a } { n _ { a } \cdot n _ { b } \cdot d }\tag{5.5-5}
$$

式中 $n _ { a } \cdot n _ { b }$ —分别为矩形桩基础长边布桩数和短边布桩数。

为应用方便，将按不同距径比 $s _ { a } / d = 2 , ~ 3 , ~ 4 , ~ 5 , ~ 6$ ，长径比 $l / d = 5$ 、10、15…100，总桩数 $n = 4 ^ { \cdots } 6 0 0$ ，各种布桩形式 $( n _ { a } / n _ { b } = 1 , 2 , \cdots 1 0 )$ ），桩基承台长宽比 $L _ { c } / B _ { c } = 1$ 、2…10，对式（5.5-5）计算出的 $\psi _ { e }$ 进行回归分析，得到规范式（5.5.9-1）。

4 等效作用分层总和法桩基最终沉降量计算式

$$
s = \psi \cdot \psi _ { e } \cdot s ^ { \prime } = \psi \cdot \psi _ { e } \cdot \sum _ { j = 1 } ^ { m } p _ { o j } \sum _ { i = 1 } ^ { n } \frac { z _ { i j } \overline { { \alpha } } _ { i j } - z _ { ( i - 1 ) j } \overline { { \alpha } } _ { ( i - 1 ) j } } { E _ { s i } }\tag{5.5-6}
$$

沉降计算公式与习惯使用的等代实体深基础分层总和法基本相同，仅增加一个等效沉降系数 $\psi _ { \it e }$ 。其中要注意的是：等效作用面位于桩端平面，等效作用面积为桩基承台投影面积，等效作用附加压力取承台底附加压力，等效作用面以下（等代实体深基底以 $\textsf { F } )$ 的应力分布按弹性半空间 Boussinesq 解确定，应力系数为角点下平均附加应力系数 $\alpha$ 。各分层沉降量$\Delta s _ { i } ^ { ' } = p _ { o } \frac { z _ { i } \alpha _ { i } - z _ { ( i - 1 ) } \alpha _ { ( i - 1 ) } } { E _ { s i } }$ ，其中 $z _ { i } \cdot  { Z } _ { ( i - 1 ) }$ 为有效作用面至 、ii −1层层底的深度；

$\alpha _ { i } \mathbf { \setminus } \alpha _ { ( i - 1 ) }$ 为按计算分块长宽比 $a / b$ 及深宽比 $z _ { i } / b \setminus z _ { ( i - 1 ) } / b$ 由附录 D 确定。 $p _ { 0 }$ 为承台底面荷载效应准永久组合附加压力，将其作用于桩端等效作用面。

5.5.11 关于桩基沉降计算经验系数 $\psi$ 。本次规范修编时，收集了软土地区上海、天津，一般第四纪土地区北京、沈阳，黄土地区西安等共计 150 份已建桩基工程的沉降观测资料，由实测沉降与计算沉降之比 $\psi$ 与沉降计算深度范围内压缩模量当量值 $E _ { s }$ 的关系如图 5.5.1，同时给出<sub>ψ</sub>值列于规范表 5.5.11。

关于预制桩沉桩挤土效应对桩基沉降的影响问题。根据收集到的上海、天津、温州地区预制桩和灌注桩基础沉降观测资料共计 110 份，将实测最终沉降量与桩长关系散点图分别表示于图 5.5-2（a）、（b）、（c）。图5.5-2 反映出一个共同规律：预制桩基础的最终沉降量显著大于灌注桩基础的最终沉降量，桩长愈小，其差异愈大。这一现象反映出预制桩因挤土沉桩产生桩土上涌导致沉降增大的负面效应。由于三个地区地层条件存在差异，桩端持力层、桩长、桩距、沉桩工艺流程等因素变化，使得预制桩挤土效应不同。为使计算沉降更符合实际，建立以灌注桩基础实测沉降与计算沉降之比 $\psi$ 随桩端压缩层范围内模量当量值 $E _ { s }$ 而变的经验值，对于饱和土中未经复打、复压、引孔沉桩的预制桩基础按表 5.5.11 所列值再乘以挤土效应系数 1.3～1.8，对于桩数多、桩距小、沉桩速率快、土体渗透性低的情况，挤土效应系数取大值；对于后注浆灌注桩则乘以 0.7～0.8 折减系数。

![](images/99402d7a901cb26ce2acc0d26631500305013380ee512b55576ee43048dfa239.jpg)  
图 5.5-1 沉降经验系数<sub>ψ</sub> 与压缩模量当量值 $\overline { { E _ { s } } }$ 的关系

![](images/f589a8f4a15261c60dde0af56b18e572bcca663af6b40723d203aec013101d36.jpg)  
（a）上海地区

![](images/ca8223d0c54b775948a48037d6af4c804b2b0cd923b37f678ce78ff9e6d117b8.jpg)  
（b）天津地区

![](images/150aaca3cda65c8f4e57f1dce488adfe1c7d04f320f0033d1e85aa81cbcaaccb.jpg)  
（c）温州地区  
图5.5-2 预制桩基础与灌注桩基础实测沉降量与桩长关系

5.5.14 关于单桩、单排桩、疏桩(桩距大于 6d)基础最终沉降量计算。工程实际中，采用一柱一桩或一柱两桩、单排桩、桩距大于 6d 的疏桩基础并非罕见。如：按变刚度调平设计的框架－核心筒结构工程中，刚度相对弱化的外围桩基，柱下布 1～3 桩者居多；剪力墙结构，常采取墙下布桩（单排桩）；框架和排架结构建筑桩基按一柱一桩或一柱二桩布置也不少。有的设计考虑承台分担荷载，即设计为复合桩基，此时承台多数为平板式或梁板式筏形承台；另一种情况是仅在柱、墙下单独设置承台，或即使设计为满堂筏形承台，由于承台底土层为软土、欠固结土、可液化、湿陷性土等原因，承台不分担荷载，或因使用要求，变形控制严格，只能考虑桩的承载作用。首先，就桩数、桩距等而言，这类桩基不能应用等效作用分层总和法，需要另行给出沉降计算方法。其次，对于复合桩基和普通桩基的计算模式应予区分。

单桩、单排桩、疏桩复合桩基沉降计算模式是基于新推导的 Mindlin 解计入桩径影响公式计算桩的附加应力，以 Boussinesq 解计算承台底压力引起的附加应力，将二者叠加按分层总和法计算沉降，计算式为规范式（5.5.14-1）～（5.5.14-5）。

![](images/8df5f3217547c51b4d5459385926920798e467873d778654601862e81565c45f.jpg)  
图 5.5-3 单桩、单排桩、疏桩基础沉降计算示意图

沉降计算点为底层柱、墙中心点，应力计算点取与沉降计算点最近的桩中心点，见图5.5-3。当沉降计算点与应力计算点不重合时，二者的沉降并不相等，但由于承台刚度的作用，在工程实践的意义上，近似取二者相同。本规范中，应力计算点的沉降包含桩端以下土层的压缩和桩身压缩，桩端以下土层的压缩应按桩端以下轴线处的附加应力计算（桩身以外土中附加应力远小于轴线处）。

承台底压力引起的沉降实际上包含两部分，一部分为回弹再压缩变形，另一部分为超出土自重部分的附加压力引起的变形。对于前者的计算较为复杂，一是回弹再压缩量对于整个基础而言分布是不均的，坑中央最大，基坑边缘最小；二是再压缩层深度及其分布难以确定。若将此二部分压缩变形分别计算，目前尚难解决。故计算时近似将全部承台底压力等效为附加压力计算沉降。

这里应着重说明三点：一是考虑单排桩、疏桩基础在基坑开挖（软土地区往往是先成桩后开挖；非软土地区，则是开挖一定深度后再成桩）时，桩对土体的回弹约束效应小，故应将回弹再压缩计入沉降量；二是当基坑深度小于 5m 时，回弹量很小，可忽略不计。三是中、小桩距桩基的桩对于土体回弹的约束效应导致回弹量减小，故其回弹再压缩可予忽略。

计算复合桩基沉降时，假定承台底附加压力为均布， $p _ { c } = \eta _ { c } f _ { a k } , \eta _ { c }$ 按 $s _ { a } > 6 d$ 取值，$f _ { a k }$ 为地基承载力特征值，对全承台分块按式（5.5.14-5）计算桩端平面以下土层的应力$\sigma _ { z c i }$ ，与基桩产生的应力 $\sigma _ { z i }$ 叠加，按规范式（5.5.14-3）计算最终沉降量。若核心筒桩群在计算点 0.6 倍桩长范围以内，应考虑其影响。

单桩、单排桩、疏桩常规桩基，取承台压力 ${ { p } _ { c } } = 0$ 即规范式（5.5.14-1）进行沉降计算。

这里应着重说明上述计算式有关的五个问题：

1 单桩、单排桩、疏桩桩基沉降计算深度相对于常规群桩要小得多，而由 Mindlin 解导出得 Geddes 应力计算式模型是作用于桩轴线的集中力，因而其桩端平面以下一定范围内应力集中现象极明显，与一定直径桩的实际性状相差甚大，远远超出土的强度，用于计算压缩层厚度很小的桩基沉降显然不妥。Geddes 应力系数与考虑桩径的 Mindlin 应力系数相比，其差异变化的特点是：愈近桩端差异愈大，桩端下l/10 处二者趋向接近；桩的长径比愈小差异愈大，如 $l / d = 1 0$ 时，桩端以下 0.008l处，Geddes 解端阻产生的竖向应力为考虑桩径的 44 倍，侧阻（按均布）产生的竖向应力为考虑桩径的 8 倍。而单桩、单排桩、疏桩的桩端以下压缩层又较小，由此带来的误差过大。故对 Mindlin应力解考虑桩径因素求解，桩端、桩 侧 阻 力 的 分 布 如 附 录 F 图 F.0.2 所 示 。 为 便 于 使 用 ， 求 得 基 桩 长 径 比$l / d = 1 0 , 1 5 , 2 0 , 2 5 , 3 0 , 4 0 \sim 1 0 0$ 的应力系数 $I _ { \mathbf { \Pi } _ { p } }$ 、 $I _ { s r }$ 、 $I _ { s t }$ 列于附录 F。

2 关于土的泊松比ν的取值。土的泊松比 $\nu = 0 . 2 5 \sim 0 . 4 2$ ；鉴于对计算结果不敏感，故统一取 $\nu = 0 . 3 5$ 计算应力系数。

3 关于相邻基桩的水平面影响范围。对于相邻基桩荷载对计算点竖向应力的影响，以水平距离 $\rho = 0 . 6 l$ （l为计算点桩长）范围内的桩为限，即取最大 $n = \rho / l = 0 . 6$ 0

4 沉降计算经验系数 $\psi$ 。这里仅对收集到的部分单桩、双桩、单排桩的试验资料进行计算。若无当地经验，取 $\psi = 1 . 0$ 。对部分单桩、单排桩沉降进行计算与实测的对比，列于表 5.5-1。

5 关于桩身压缩。由表 5.5-1 单桩、单排桩实测与计算沉降比较可见，桩身压缩比 $s _ { e } / s$ 随桩的长径比 $l / d$ 增大和桩端持力层刚度增大而增加。如 CCTV，长径比 $l / d = 4 3 , \ 2 8$ ，桩端持力层为卵砾、中粗砂层，Es≥100MPa，桩身压缩分别为 22mm， $s _ { e } / s = 8 8 \%$ ；14.4mm，$s _ { e } / s = 5 9 \%$ 。因此，本规范第 5.5.14 条规定应计入桩身压缩。这是基于单桩、单排桩总沉降量较小，桩身压缩比例超过 50%，若忽略桩身压缩，则引起的误差过大。

6 桩身弹性压缩的计算。基于桩身材料的弹性假定及桩侧阻力呈矩形、三角形分布，由下式可简化计算桩身弹性压缩量：

$$
s _ { e } = \frac { 1 } { A E _ { \mathrm { p } } } \int _ { 0 } ^ { l } [ Q _ { 0 } - \pi d ] _ { 0 } ^ { z } q _ { \mathrm { s } } ( z ) \mathrm { d } z ] \mathrm { d } z = \xi _ { \mathrm { e } } \frac { Q _ { 0 } l } { A E _ { \mathrm { p } } }
$$

对于端承型桩， $\xi _ { \mathrm { e } } = 1 . 0 $ ；对于摩擦型桩，随桩侧阻力份额增加和桩长增加， $\xi _ { \mathrm { e } }$ 减小；$\xi _ { \mathrm { e } } = 1 / 2 { \sim } 2 / 3$

表5.5-1 单桩、单排桩计算与实测沉降
<table><tr><td colspan="2" rowspan="2">项目</td><td colspan="1" rowspan="2">桩顶特征荷载(kN)</td><td colspan="1" rowspan="2">桩长/桩径(m)</td><td colspan="1" rowspan="2">压缩模量(MPa)</td><td colspan="3" rowspan="1">计算沉降(mm)</td><td colspan="1" rowspan="2">实测沉降(mm)</td><td colspan="1" rowspan="2"> $\mathrm { ~ S ~ } _ { \ast \ast \ast }$  $/ { \bf S _ { \mathrm { ~ i f ~ } } }$ </td><td colspan="1" rowspan="2">备注</td></tr><tr><td colspan="1" rowspan="1">桩端土压缩(mm)</td><td colspan="1" rowspan="1">桩身压缩(mm)</td><td colspan="1" rowspan="1">预估总沉降量(mm)</td></tr><tr><td colspan="1" rowspan="5">长青大厦</td><td colspan="1" rowspan="1">4#</td><td colspan="1" rowspan="1">2400</td><td colspan="1" rowspan="1">17.8/0.8</td><td colspan="1" rowspan="1">100</td><td colspan="1" rowspan="1">0.8</td><td colspan="1" rowspan="1">1.4</td><td colspan="1" rowspan="1">2.2</td><td colspan="1" rowspan="1">1.76</td><td colspan="1" rowspan="1">0.80</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">3#</td><td colspan="1" rowspan="1">5600</td><td colspan="1" rowspan="4"></td><td colspan="1" rowspan="4"></td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">3.4</td><td colspan="1" rowspan="1">6.3</td><td colspan="1" rowspan="1">5.60</td><td colspan="1" rowspan="1">0.89</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">2#</td><td colspan="1" rowspan="1">4800</td><td colspan="1" rowspan="1">2.3</td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">5.2</td><td colspan="1" rowspan="1">5.66</td><td colspan="1" rowspan="1">1.09</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="2">1#</td><td colspan="1" rowspan="1">4000</td><td colspan="1" rowspan="1">1.8</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">4.2</td><td colspan="1" rowspan="1">4.93</td><td colspan="1" rowspan="1">1.17</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">2400</td><td colspan="1" rowspan="1">0.9</td><td colspan="1" rowspan="1">1.5</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">3.04</td><td colspan="1" rowspan="1">1.27</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="2">皇冠大厦</td><td colspan="1" rowspan="1">465#</td><td colspan="1" rowspan="1">6000</td><td colspan="1" rowspan="2">15/0.8</td><td colspan="1" rowspan="2">100</td><td colspan="1" rowspan="1">3.6</td><td colspan="1" rowspan="1">2.8</td><td colspan="1" rowspan="1">6.4</td><td colspan="1" rowspan="1">4.74</td><td colspan="1" rowspan="1">0.74</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">467#</td><td colspan="1" rowspan="1">5000</td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">2.3</td><td colspan="1" rowspan="1">5.2</td><td colspan="1" rowspan="1">4.55</td><td colspan="1" rowspan="1">0.88</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="3">北京SOHO</td><td colspan="1" rowspan="1">S1</td><td colspan="1" rowspan="1">8000</td><td colspan="1" rowspan="1">29.5/1.0</td><td colspan="1" rowspan="1">70</td><td colspan="1" rowspan="1">2.8</td><td colspan="1" rowspan="1">4.7</td><td colspan="1" rowspan="1">7.5</td><td colspan="1" rowspan="1">13.30</td><td colspan="1" rowspan="1">1.77</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S2</td><td colspan="1" rowspan="1">6500</td><td colspan="1" rowspan="1">29.5/0.8</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">3.8</td><td colspan="1" rowspan="1">6.5</td><td colspan="1" rowspan="1">10.3</td><td colspan="1" rowspan="1">9.88</td><td colspan="1" rowspan="1">0.96</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S3</td><td colspan="1" rowspan="1">8000</td><td colspan="1" rowspan="1">29.5/1.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.8</td><td colspan="1" rowspan="1">4.7</td><td colspan="1" rowspan="1">7.5</td><td colspan="1" rowspan="1">9.61</td><td colspan="1" rowspan="1">1.28</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="3">洛口试桩*</td><td colspan="1" rowspan="1">D-8</td><td colspan="1" rowspan="1">316</td><td colspan="1" rowspan="1">4.5/0.25</td><td colspan="1" rowspan="1">8</td><td colspan="1" rowspan="1">16.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">20</td><td colspan="1" rowspan="1">1.25</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">G-19</td><td colspan="1" rowspan="1">280</td><td colspan="1" rowspan="1">4.5/0.25</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">28.7</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">23.9</td><td colspan="1" rowspan="1">0.83</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">G-24</td><td colspan="1" rowspan="1">201.7</td><td colspan="1" rowspan="1">4.5/0.25</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">28.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">30</td><td colspan="1" rowspan="1">1.07</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="6">北京电视中心</td><td colspan="1" rowspan="1">S1</td><td colspan="1" rowspan="1">7200</td><td colspan="1" rowspan="1">27/1.0</td><td colspan="1" rowspan="1">70</td><td colspan="1" rowspan="1">2.6</td><td colspan="1" rowspan="1">3.9</td><td colspan="1" rowspan="1">6.5</td><td colspan="1" rowspan="1">7.41</td><td colspan="1" rowspan="1">1.14</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S2</td><td colspan="1" rowspan="1">7200</td><td colspan="1" rowspan="1">27/1.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.6</td><td colspan="1" rowspan="1">3.9</td><td colspan="1" rowspan="1">6.5</td><td colspan="1" rowspan="1">9.59</td><td colspan="1" rowspan="1">1.48</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S3</td><td colspan="1" rowspan="1">7200</td><td colspan="1" rowspan="1">27/1.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.6</td><td colspan="1" rowspan="1">3.9</td><td colspan="1" rowspan="1">6.5</td><td colspan="1" rowspan="1">6.48</td><td colspan="1" rowspan="1">1.00</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S4</td><td colspan="1" rowspan="1">5600</td><td colspan="1" rowspan="1">27/0.8</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.5</td><td colspan="1" rowspan="1">4.8</td><td colspan="1" rowspan="1">7.3</td><td colspan="1" rowspan="1">8.84</td><td colspan="1" rowspan="1">1.21</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S5</td><td colspan="1" rowspan="1">5600</td><td colspan="1" rowspan="1">27/0.8</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.5</td><td colspan="1" rowspan="1">4.8</td><td colspan="1" rowspan="1">7.3</td><td colspan="1" rowspan="1">7.82</td><td colspan="1" rowspan="1">1.07</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S6</td><td colspan="1" rowspan="1">5600</td><td colspan="1" rowspan="1">27/0.8</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.5</td><td colspan="1" rowspan="1">4.8</td><td colspan="1" rowspan="1">7.3</td><td colspan="1" rowspan="1">8.18</td><td colspan="1" rowspan="1">1.12</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="9">北京银泰中心</td><td colspan="1" rowspan="1">A-S1</td><td colspan="1" rowspan="1">9600</td><td colspan="1" rowspan="1">30/1.1</td><td colspan="1" rowspan="1">70</td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">4.5</td><td colspan="1" rowspan="1">7.4</td><td colspan="1" rowspan="1">3.99</td><td colspan="1" rowspan="1">0.54</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">A-S1-1</td><td colspan="1" rowspan="1">6800</td><td colspan="1" rowspan="8"></td><td colspan="1" rowspan="8"></td><td colspan="1" rowspan="1">1.6</td><td colspan="1" rowspan="1">3.2</td><td colspan="1" rowspan="1">4.8</td><td colspan="1" rowspan="1">2.59</td><td colspan="1" rowspan="1">0.54</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">A-S1-2</td><td colspan="1" rowspan="1">6800</td><td colspan="1" rowspan="1">1.6</td><td colspan="1" rowspan="1">3.2</td><td colspan="1" rowspan="1">4.8</td><td colspan="1" rowspan="1">3.16</td><td colspan="1" rowspan="1">0.66</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">B-S3</td><td colspan="1" rowspan="1">9600</td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">4.5</td><td colspan="1" rowspan="1">7.4</td><td colspan="1" rowspan="1">3.87</td><td colspan="1" rowspan="1">0.52</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">B1-14</td><td colspan="1" rowspan="1">5100</td><td colspan="1" rowspan="1">1.0</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">3.4</td><td colspan="1" rowspan="1">1.53</td><td colspan="1" rowspan="1">0.45</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">B-S1-2</td><td colspan="1" rowspan="1">5100</td><td colspan="1" rowspan="1">1.0</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">3.4</td><td colspan="1" rowspan="1">1.96</td><td colspan="1" rowspan="1">0.58</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">C-S2</td><td colspan="1" rowspan="1">9600</td><td colspan="1" rowspan="1">2.9</td><td colspan="1" rowspan="1">4.5</td><td colspan="1" rowspan="1">7.4</td><td colspan="1" rowspan="1">4.28</td><td colspan="1" rowspan="1">0.58</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">C-S1-1</td><td colspan="1" rowspan="1">5100</td><td colspan="1" rowspan="1">1.0</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">3.4</td><td colspan="1" rowspan="1">3.09</td><td colspan="1" rowspan="1">0.91</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">C-S1-2</td><td colspan="1" rowspan="1">5100</td><td colspan="1" rowspan="1">1.0</td><td colspan="1" rowspan="1">2.4</td><td colspan="1" rowspan="1">3.4</td><td colspan="1" rowspan="1">2.85</td><td colspan="1" rowspan="1">0.84</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="6">CCTV*</td><td colspan="1" rowspan="1">TP-A1</td><td colspan="1" rowspan="1">33000</td><td colspan="1" rowspan="1">51.7/1.2</td><td colspan="1" rowspan="1">120</td><td colspan="1" rowspan="1">3.3</td><td colspan="1" rowspan="1">22.5</td><td colspan="1" rowspan="1">25.8</td><td colspan="1" rowspan="1">21.78</td><td colspan="1" rowspan="1">0.85</td><td colspan="1" rowspan="1">1.98</td></tr><tr><td colspan="1" rowspan="1">TP-A2</td><td colspan="1" rowspan="1">30250</td><td colspan="1" rowspan="1">51.7/1.2</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">2.5</td><td colspan="1" rowspan="1">20.6</td><td colspan="1" rowspan="1">23.1</td><td colspan="1" rowspan="1">21.44</td><td colspan="1" rowspan="1">0.93</td><td colspan="1" rowspan="1">5.22</td></tr><tr><td colspan="1" rowspan="1">TP-A3</td><td colspan="1" rowspan="1">33000</td><td colspan="1" rowspan="1">53.4/1.2</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">3.0</td><td colspan="1" rowspan="1">23.2</td><td colspan="1" rowspan="1">26.2</td><td colspan="1" rowspan="1">18.78</td><td colspan="1" rowspan="1">0.72</td><td colspan="1" rowspan="1">1.78</td></tr><tr><td colspan="1" rowspan="1">TP-B1</td><td colspan="1" rowspan="1">33000</td><td colspan="1" rowspan="1">33.4/1.2</td><td colspan="1" rowspan="1">100</td><td colspan="1" rowspan="1">10.0</td><td colspan="1" rowspan="1">14.5</td><td colspan="1" rowspan="1">24.5</td><td colspan="1" rowspan="1">20.92</td><td colspan="1" rowspan="1">0.85</td><td colspan="1" rowspan="1">5.38</td></tr><tr><td colspan="1" rowspan="1">TP-B2</td><td colspan="1" rowspan="1">33000</td><td colspan="1" rowspan="1">33.4/1.2</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">10.0</td><td colspan="1" rowspan="1">14.5</td><td colspan="1" rowspan="1">24.5</td><td colspan="1" rowspan="1">14.50</td><td colspan="1" rowspan="1">0.59</td><td colspan="1" rowspan="1">3.79</td></tr><tr><td colspan="1" rowspan="1">TP-B3</td><td colspan="1" rowspan="1">35000</td><td colspan="1" rowspan="1">33.4/1.2</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">11.0</td><td colspan="1" rowspan="1">15.4</td><td colspan="1" rowspan="1">26.4</td><td colspan="1" rowspan="1">21.80</td><td colspan="1" rowspan="1">0.83</td><td colspan="1" rowspan="1">3.32</td></tr></table>

注： ①洛口试桩为单排桩（分别是单排2桩，4桩，6桩），采用桩顶极限荷载。  
②CCTV试桩备注栏为实测桩端沉降，采用桩顶极限荷载。  
5.5.15 上述单桩、单排桩、疏桩基础及其复合桩基的沉降计算深度均采用应力比法，即按$\sigma _ { z } + \sigma _ { z c } = 0 . 2 \sigma _ { c }$ 确定。

关于单桩、单排桩、疏桩复合桩基沉降计算方法的可靠性问题。从表 5.5-1 单桩、单排桩静载试验实测与计算比较来看，还是具有较大可靠性。采用考虑桩径因素的 Mindlin 解进行单桩应力计算，较之 Geddes 集中应力公式应该说是前进了一大步。其缺陷与其他手算方法一样，不能考虑承台整体和上部结构刚度调整沉降的作用。因此，这种手算方法主要用于初步设计阶段，最终应采用共同作用有限元方法进行分析。

为说明规范第3.1.8条变刚度调平设计要点及规范第5.5.14条疏桩复合桩基沉降计算过程，以某框架－核心筒结构为例，叙述如下。

## 1 概念设计

## 1.1 桩型、桩径、桩长、桩距、桩端持力层、单桩承载力

该办公楼由地上 36 层、地下七层与周围地下七层车库连成一体，基础埋深 26m。框架—核心筒结构。建筑标准层平面图见图 5.5-4，立面图见图 5.5-5，主体高度 156m。拟建场地地层柱状土如图 5.5-6，第⑨层为卵石—圆砾，第⒀层为细—中砂，是桩基础良好持力层。采用后注浆灌注桩桩筏基础，设计桩径 1000mm。按强化核心筒桩基的竖向支承刚度、相对弱化外围框架柱桩基竖向支承刚度的总体思路，核心筒采用常规桩基，桩长 25m，外围框架采用复合桩基，桩长 15m。核心筒桩端持力层选为第⒀层细—中砂，单桩承载力特征值$\mathrm { R a } { = } 9 5 0 0 \mathrm { k N }$ ，桩距 $s _ { a } = 3 \mathrm { d }$ ；外围边框架柱采用复合桩基础，荷载由桩土共同承担，单桩承载力特征值 $\mathrm { R a } { = } 7 0 0 0 \mathrm { k N } .$

![](images/2f7f6aa35a1d7a78f3f992846a942109026a7d5359c90e484a99f83901bc23ba.jpg)  
图5.5-4 标准层平面图

![](images/4ec94651e1afa7f3993076e9b66f2dc41b81324121e83bdd03e8d202dc1486d5.jpg)

![](images/7ab108c26535aedfb326a6e191505f12d706f1fec813aa86f497990c6fe6adf0.jpg)  
图 5.5-5 立面图  
图5.5-6 场地地层柱状土

## 1.2 承台结构形式

由于变刚度调平布桩起到减小承台筏板整体弯距的作用，板厚可减少。核心筒承台采用平 板 式 ， 厚 度 $h _ { 1 } = 2 2 0 0 m m$ ； 外 围 框 架 采 用 梁 板 式 筏 板 承 台 ， 梁 截 面$b _ { b } \times h _ { b } = 2 0 0 0 m m \times 2 2 0 0 m m$ ，板厚 $h _ { 2 } = 1 6 0 0 m m$ 。与主体相连裙房（含地下室）采用天然

地基，梁板式片筏基础。

## 2 基桩承载力计算与布桩

## 2.1 核心筒

荷载效应标准组合(含承台自重)： $N _ { \mathrm { c k } } { = } 8 4 3 5 9 2 \mathrm { k N }$

基桩承载力 $\mathrm { R a } { = } 9 5 0 0$ ,每个核心筒布桩 90 根，并使桩反力合力点与荷载重心接近重合。偏心距如下：

左核心筒荷载偏心距离： $\Delta \mathrm { X = - 0 . ~ 0 4 m } ; \Delta \mathrm { Y = } 0 . 2 6 \mathrm { m }$

右核心筒荷载偏心距离： $\Delta \mathrm { X = 0 . ~ 0 4 m ; ~ } ~ \Delta \mathrm { Y = 0 . ~ 1 5 m ; }$

9500kN x 90=855000kN>843592 kN；

## 2.2 外围边框架柱

柱下布桩 3 根，

单根复合基桩承台面积 $A _ { c } = ( 9 m \times 7 . 5 m - 2 . 3 6 ) / 3 = 2 1 . 7 m ^ { 2 }$

单柱结构荷载标准值 $F _ { \scriptscriptstyle k } = 3 6 0 2 5 k N$

承台自重 $G _ { k } = [ 2 2 . 5 \times 1 . 2 + 2 . 2 \times ( 2 . 0 + 3 . 5 + 3 . 5 + 3 . 5 ) ] \times 2 5 / 3 = 3 8 4 k N$

承台效应系数 $\eta _ { c }$ 取 0.7，地基承载力特征值 $f _ { a k } = 3 5 0 k P a$

复合基桩承载力特征值

$$
R = R _ { a } + \eta _ { c } f _ { a k } A _ { c } = 7 0 0 0 + 0 . 7 \times 3 5 0 \times 2 1 . 7 = 1 2 3 1 7 k N \approx ( F _ { k } / 3 + G _ { k } ) = 1 2 3 9 2 k N \times 3 0 0 ^ { - 1 2 } m ^ { 2 }
$$

桩基础平面布置图见图 5.5-7。

![](images/01ef92794e2e6abbe94f3d52b4266c917e3351cc4d97f6fd240a88320bc6a68d.jpg)  
图5.5-7 桩基础及承台布置图

## 3 沉降计算

3.1 核心筒沉降采用等效作用分层总和法计算

附加压力 $p _ { _ o } = 6 8 0 k P a ~ , L _ { c } = 3 2 m , B _ { _ c } = 2 1 . 5 m , n = 9 0 , d = 1 . 0 m$ ， = 25ml ；

$$
n _ { b } = \sqrt { n \cdot B _ { c } / L _ { c } } \ = 7 . 7 5 , l / d = 2 5 , s _ { a } / d = 3 ;
$$

由附录 E 得：

= 1/ BL ， dl = 25/ 时， $C _ { o } = 0 . 0 6 3 , C _ { 1 } = 1 . 5 0 0 , C _ { 2 } = 7 . 8 2 2$

= 2/ BL ， dl = 25/ 时，C = 118.0 ， 565.1 C = ， 826.6 C = ；

$\psi _ { e 1 } = C _ { o } + \frac { n _ { b } - 1 } { C _ { 1 } ( n _ { b } - 1 ) + C _ { 2 } } = 0 . 4 4 , \psi _ { e 2 } = 0 . 5 0$ ，插值得： $\psi _ { \mathscr { e } } = 0 . 4 7$

外围框架柱桩基对核心筒桩端以下应力的影响，按规范第 5.5.14 条计算其对核心筒计算点桩端平面以下的应力影响，进行叠加，按单向压缩分层总和法计算核心筒沉降。

沉降计算深度由 $\sigma _ { z } = 0 . 2 \sigma _ { c }$ 得： $z _ { n } = 2 0 m$ ;

压缩模量当量值： $E _ { s } = 3 5 M P a$

由规范第 5.5.11 条得： $\psi = 0 . 5$ ；采用后注浆施工工艺乘以 0.7 折减系数。

由规范第 5.5.7 条及第 5.5.12 条得： $s ^ { ' } = 2 7 2 m m$

最终沉降量： $s = \psi \cdot \psi _ { \circ } \cdot s \stackrel { \cdot } { s ^ { \cdot } } = 0 . 5 \times 0 . 7 \times 0 . 4 7 \times 2 7 2 m m = 4 5 m m$ C

## 3.1 边框架复合桩基沉降计算，采用复合应力分层总和法，即按规范式（5.5.14-3）

计算范围见图 5.5-8，计算参数及结果列表于 5.5-2。

沉降计算荷载应考虑回弹再压缩，采用准永久荷载效应组合的总荷载为等效附加荷载；桩顶荷载取 $Q = 7 0 0 0 k N$ ；

承台土压力，近似取 $p _ { c k } = \eta _ { c } f _ { a k } = 2 4 5 k P a$

用应力比法得计算深度： $z _ { n } = 6 . 0 m$ ，桩身压缩量 $s _ { e } = 2 m m$ o

最终沉降量， $s = \psi \cdot s ^ { ' } + s _ { , } = 0 . 7 \mathrm { x } 3 0 . 0 \mathrm { m m } + 2 . \ 0 \mathrm { m m } = 2 3 \mathrm { m m }$ (采用后注浆乘以0.7 折减系数)。

上述沉降计算只计入相邻基桩对桩端平面以下应力的影响，也未考虑筏板整体刚度和上部结构刚度对调整差异沉降的贡献，故实际差异沉降比上述计算值要小。

![](images/3ebc0877586fceb551b0585286e43e9114d917ce9b95261cd29de5e5f0b86e77.jpg)  
图5.5-8 复合桩基沉降计算范围及计算点示意图

表 5.5-2 框架柱沉降
<table><tr><td colspan="1" rowspan="1">σz/l</td><td colspan="1" rowspan="1"> $\sigma _ { z i }$  $\left( \mathrm { k P a } \right)$ </td><td colspan="1" rowspan="1"> $\sigma _ { z c i }$  $\left( \mathrm { k P a } \right)$ </td><td colspan="1" rowspan="1"> $\sum \sigma$  $\left( \mathrm { k P a } \right)$ </td><td colspan="1" rowspan="1"> $0 . 2 \sigma _ { c i }$  $\left( \mathrm { k P a } \right)$ </td><td colspan="1" rowspan="1">Es $\left( \mathrm { M P a } \right)$ </td><td colspan="1" rowspan="1">分层沉降(mm)</td></tr><tr><td colspan="1" rowspan="1">1.004</td><td colspan="1" rowspan="1">1319.87</td><td colspan="1" rowspan="1">118.65</td><td colspan="1" rowspan="1">1438.52</td><td colspan="1" rowspan="1">168.25</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.62</td></tr><tr><td colspan="1" rowspan="1">1.008</td><td colspan="1" rowspan="1">1279.44</td><td colspan="1" rowspan="1">118.21</td><td colspan="1" rowspan="1">1397.65</td><td colspan="1" rowspan="1">168.51</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.60</td></tr><tr><td colspan="1" rowspan="1">1.012</td><td colspan="1" rowspan="1">1227.14</td><td colspan="1" rowspan="1">117.77</td><td colspan="1" rowspan="1">1344.91</td><td colspan="1" rowspan="1">168.76</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.58</td></tr><tr><td colspan="1" rowspan="1">1.016</td><td colspan="1" rowspan="1">1162.57</td><td colspan="1" rowspan="1">117.34</td><td colspan="1" rowspan="1">1279.91</td><td colspan="1" rowspan="1">169.02</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.55</td></tr><tr><td colspan="1" rowspan="1">1.020</td><td colspan="1" rowspan="1">1088.67</td><td colspan="1" rowspan="1">116.91</td><td colspan="1" rowspan="1">1205.58</td><td colspan="1" rowspan="1">169.28</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.52</td></tr><tr><td colspan="1" rowspan="1">1.024</td><td colspan="1" rowspan="1">1009.80</td><td colspan="1" rowspan="1">116.48</td><td colspan="1" rowspan="1">1126.28</td><td colspan="1" rowspan="1">169.53</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.49</td></tr><tr><td colspan="1" rowspan="1">1.028</td><td colspan="1" rowspan="1">930.21</td><td colspan="1" rowspan="1">116.06</td><td colspan="1" rowspan="1">1046.27</td><td colspan="1" rowspan="1">169.79</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.46</td></tr><tr><td colspan="1" rowspan="1">1.040</td><td colspan="1" rowspan="1">714.80</td><td colspan="1" rowspan="1">114.80</td><td colspan="1" rowspan="1">829.60</td><td colspan="1" rowspan="1">170.56</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">1.09</td></tr><tr><td colspan="1" rowspan="1">1.060</td><td colspan="1" rowspan="1">473.19</td><td colspan="1" rowspan="1">112.74</td><td colspan="1" rowspan="1">585.93</td><td colspan="1" rowspan="1">171.84</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">1.30</td></tr><tr><td colspan="1" rowspan="1">1.080</td><td colspan="1" rowspan="1">339.68</td><td colspan="1" rowspan="1">110.73</td><td colspan="1" rowspan="1">450.41</td><td colspan="1" rowspan="1">173.12</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">1.01</td></tr><tr><td colspan="1" rowspan="1">1.100</td><td colspan="1" rowspan="1">263.05</td><td colspan="1" rowspan="1">108.78</td><td colspan="1" rowspan="1">371.83</td><td colspan="1" rowspan="1">174.4</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.85</td></tr><tr><td colspan="1" rowspan="1">1.120</td><td colspan="1" rowspan="1">215.47</td><td colspan="1" rowspan="1">106.87</td><td colspan="1" rowspan="1">322.34</td><td colspan="1" rowspan="1">175.68</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.75</td></tr><tr><td colspan="1" rowspan="1">1.14</td><td colspan="1" rowspan="1">183.49</td><td colspan="1" rowspan="1">105.02</td><td colspan="1" rowspan="1">288.51</td><td colspan="1" rowspan="1">176.96</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.68</td></tr><tr><td colspan="1" rowspan="1">1.16</td><td colspan="1" rowspan="1">160.24</td><td colspan="1" rowspan="1">103.21</td><td colspan="1" rowspan="1">263.45</td><td colspan="1" rowspan="1">178.24</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.62</td></tr><tr><td colspan="1" rowspan="1">1.18</td><td colspan="1" rowspan="1">142.34</td><td colspan="1" rowspan="1">101.44</td><td colspan="1" rowspan="1">243.78</td><td colspan="1" rowspan="1">179.52</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.58</td></tr><tr><td colspan="1" rowspan="1">1.2</td><td colspan="1" rowspan="1">127.88</td><td colspan="1" rowspan="1">99.72</td><td colspan="1" rowspan="1">227.60</td><td colspan="1" rowspan="1">180.80</td><td colspan="1" rowspan="1">150</td><td colspan="1" rowspan="1">0.55</td></tr><tr><td colspan="1" rowspan="1">1.3</td><td colspan="1" rowspan="1">82.14</td><td colspan="1" rowspan="1">91.72</td><td colspan="1" rowspan="1">173.86</td><td colspan="1" rowspan="1">187.20</td><td colspan="1" rowspan="1">18</td><td colspan="1" rowspan="1">18.30</td></tr><tr><td colspan="1" rowspan="1">1.4</td><td colspan="1" rowspan="1">57.63</td><td colspan="1" rowspan="1">84.61</td><td colspan="1" rowspan="1">142.24</td><td colspan="1" rowspan="1">193.60</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="6" rowspan="1">最终沉降量(mm)</td><td colspan="1" rowspan="1">30</td></tr></table>

注：z为承台底至应力计算点的竖向距离。

4 按上部结构刚度－承台－桩土相互作用有限元法计算沉降。按共同作用有限元分析程序计算所得沉降等值线如图 5.5-9 所示。从中看出，最大沉降为 40mm，最大差异沉降Δ$\mathrm { S _ { m a x } { = } 0 } . 0 0 0 5 L 0$ ，仅为规范允许值的 1/4。

![](images/027f5b395161196cfa5e3211046a5380370bceba8d1f9316e1b48e37bb4241a7.jpg)  
图5.5-9 共同作用分析沉降等值线

## 5.6 软土地基减沉复合疏桩基础

5.6.1 软土地基减沉复合疏桩基础的设计应遵循两个原则，一是桩和桩间土在受荷变形过程中始终确保两者共同分担荷载，因此单桩承载力宜控制在较小范围，桩的横截面尺寸一般宜选择 ${ \phantom { 0 } } \times 2 0 0 { \sim } \phantom { 0 } \infty 4 0 0$ （或 $2 0 0 \times 2 0 0 { \sim } 3 0 0 \times 3 0 0 )$ ），桩应穿越上部软土层，桩端支承于相对较硬土层；二是桩距 $\mathrm { S _ { a } } { > } 5 { \sim } 6 \mathrm { d }$ ，以确保桩间土的荷载分担比足够大。

减沉复合疏桩基础承台型式可采用两种，一种是筏式承台，多用于承载力小于荷载要求和建筑物对差异沉降控制较严或带有地下室的情况；另一种是条形承台，但承台面积系数（与首层面积相比）较大，多用于无地下室的多层住宅。

桩数除满足承载力要求外，尚应经沉降计算最终确定。

## 5.6.2 减沉复合疏桩基础的沉降计算

对于复合疏桩基础而言，与常规桩基相比其沉降性状有两个特点。一是桩的沉降发生塑性刺入的可能性大，在受荷变形过程中桩、土分担荷载比随土体固结而使其在一定范围变动，随固结变形逐渐完成而趋于稳定。二是桩间土体的压缩固结受承台压力作用为主，受桩、土相互作用影响居次。由于承台底面桩、土的沉降是相等的，桩基的沉降既可通过计算桩的沉降，也可通过计算桩间土沉降实现。桩的沉降包含桩端平面以下土的压缩和塑性刺入（忽略桩的弹性压缩），同时应考虑承台土反力对桩沉降的影响。桩间土的沉降包含承台底土的压缩和桩对土的影响。为了回避桩端塑性刺入这一难以计算的问题，我们采取计算桩间土沉降的方法。

基础平面中点最终沉降计算式为： $s = \psi ( s _ { { } _ { s } } + s _ { { } _ { s p } } )$ o

1 承台底地基土附加应力作用下的压缩变形沉降 $S _ { s }$ 。按 Bouissinesq 解计算土中的附加应力，按单向压缩分层总和法计算沉降，与常规浅基沉降计算模式相同。

关于承台底附加压力 $p _ { o }$ ，考虑到桩的刺入变形导致承台分担荷载量增大，故计算 $p _ { o }$ 时 乘以刺入变形影响系数，对于粘性土 $\textit { \Pi } _ { p } = 1 . ~ 3 0$ ，粉土 $\eta _ { \mathrm { \Delta \it { p } } } = 1 . 1 5$ ，砂土 $\textit { \eta } _ { p } = 1 . ~ 0$

2 关于桩对土影响的沉降增加值 $S _ { s p }$ 。桩侧阻力引起桩周土的沉降，按桩侧剪切位移传递法计算，桩侧土离桩中心任一点r的竖向位移为：

$$
w _ { r } = { \frac { \tau _ { o } r _ { o } } { G _ { s } } } \int _ { r } ^ { r _ { m } } { \frac { d _ { r } } { r } } = { \frac { \tau _ { o } r _ { o } } { G _ { s } } } \ln { \frac { r _ { m } } { r } }\tag{5.6-1}
$$

减沉桩桩端阻力比例较小，端阻力对承台底地基土位移的影响也较小，予以忽略。

式（5.6-1）中，τ 为桩侧阻力平均值； r 为桩半径； $\tau _ { o }$ $r _ { o }$ $G _ { s }$ 为土的剪切模量，$G _ { s } = E _ { o } / 2 ( 1 + \nu )$ ，v为泊松比,软土取 $\nu = 0 . 4$ $E _ { o }$ 为土的变形模量，其理论关系式$E _ { o } = 1 - \frac { 2 \nu ^ { 2 } } { ( 1 - \nu ) } E _ { s } \approx 0 . 5 E _ { s }$ ， $E _ { s }$ 为土的压缩模量；软土桩侧土剪切位移最大半径 $r _ { m }$ ，软土地区取 $r _ { m } = 8 d$ 。将式（5.6-1）进行积分，求得任一基桩桩周碟形位移体积，为：

$$
V _ { s p } = \int _ { o } ^ { 2 \pi } \int _ { r _ { o } } ^ { r _ { m } } \frac { \tau _ { o } r _ { o } } { G _ { s } } r \ln \frac { r _ { m } } { r } d r d \theta = \frac { 2 \pi \tau _ { o } r _ { o } } { G _ { s } } \Bigg ( \frac { r _ { o } ^ { 2 } } { 2 } \ln \frac { r _ { o } } { r _ { m } } + \frac { r _ { m } ^ { 2 } } { 4 } - \frac { r _ { o } ^ { 2 } } { 4 } \Bigg )\tag{5.6-2}
$$

桩对土的影响值 $S _ { s p }$ 为单一基桩桩周位移体积除以圆面积 $\pi \big ( r _ { m } ^ { 2 } - r _ { o } ^ { 2 } \big )$ ；另考虑桩距较小时剪切位移的重叠效应，当桩侧土剪切位移最大半径 $r _ { m }$ 大于平均桩距 $s _ { a }$ 时，引入近似重叠系数 $\pi ( r _ { m } / \overline { { s _ { a } } } ) ^ { 2 }$ ，则

$$
\begin{array} { c c l } { \displaystyle { s _ { s p } = \frac { V _ { s p } } { \pi ( r _ { m } ^ { 2 } - r _ { o } ^ { 2 } ) } \cdot \pi \frac { r _ { m } ^ { 2 } } { s _ { a } ^ { 2 } } = \frac { \frac { 8 ( 1 + \nu ) \pi \tau _ { o } r _ { o } } { E _ { s } } \left( \frac { r _ { o } ^ { 2 } } { 2 } \ln \frac { r _ { o } } { r _ { m } } + \frac { r _ { m } ^ { 2 } } { 4 } - \frac { r _ { o } ^ { 2 } } { 4 } \right) } { \pi ( r _ { m } ^ { 2 } - r _ { o } ^ { 2 } ) } \cdot \pi \frac { r _ { m } ^ { 2 } } { \overline { { s _ { a } } } ^ { 2 } } } } \\ { \displaystyle { = \frac { ( 1 + \nu ) 8 \pi \tau _ { o } } { 4 E _ { s } } \cdot \frac { 1 } { \left( s _ { a } / d \right) ^ { 2 } } \cdot \frac { r _ { m } ^ { 2 } \left( \frac { r _ { o } ^ { 2 } } { 2 } \ln \frac { r _ { o } } { r _ { m } } + \frac { r _ { m } ^ { 2 } } { 4 } - \frac { r _ { o } ^ { 2 } } { 4 } \right) } { \left( r _ { m } ^ { 2 } - r _ { o } ^ { 2 } \right) r _ { o } } } } \end{array}
$$

因 $r _ { m } = 8 d > > r _ { o }$ ，且 $\tau _ { o } = q _ { s u }$ ，v = 4.0 ，故上式简化为：

$$
s _ { s p } = \frac { 2 8 0 q _ { s u } } { E _ { s } } \cdot \frac { d } { \left( s _ { a } / d \right) ^ { 2 } } ;
$$

因此， $s = \psi ( s _ { s } + s _ { s p } ) ; s _ { s } = 4 p _ { 0 } \sum _ { i = 1 } ^ { m } \frac { z _ { i } \overline { { \alpha } } _ { i } - z _ { ( i - 1 ) } \overline { { \alpha } } _ { ( i - 1 ) } } { E _ { s i } } , s _ { s p } = 2 8 0 \frac { \overline { { q _ { s u } } } } { E _ { s } } \cdot \frac { d } { \left( s _ { a } / d \right) ^ { 2 } } ;$

一般地， $\overline { { { q _ { s u } } } } = 3 0 k P a ~ , ~ \overline { { { E _ { s } } } } = 2 M P a ~ , ~ s _ { a } / d = 6 ~ , ~ d = 0 . 4 m$

$$
s _ { s p } = { \frac { 2 8 0 q _ { s u } } { E _ { s } } } \cdot { \frac { d } { \left( s _ { a } / d \right) ^ { 2 } } } = 2 8 0 \times { \frac { 3 0 ( k P a ) } { 2 ( M P a ) } } \times { \frac { 1 } { 3 6 } } \times 0 . 4 ( m ) = 4 7 m m \ ,
$$

## 3 条形承台减沉复合疏桩基础沉降计算

无地下室多层住宅多数将承台设计为墙下条形承台板，条基之间净距较小，若按实际

平面计算相邻影响十分繁锁，为此，宜将其简化为等效平板式承台，按角点法分块计算基础中点沉降。

## 4 工程验证

表 5.6-2 软土地基减沉复合疏桩基础计算沉降与实测沉降
<table><tr><td rowspan=1 colspan=1>名称(编号)</td><td rowspan=1 colspan=1>建筑物层数(地下)/附加压力(kN)</td><td rowspan=1 colspan=1>基础平面尺寸(mxm)</td><td rowspan=1 colspan=1>桩径 d (m)/桩长L(m)</td><td rowspan=1 colspan=1>承台埋深(m) / 桩数</td><td rowspan=1 colspan=1>桩端持力层</td><td rowspan=1 colspan=1>计算沉降(mm)</td><td rowspan=1 colspan=1>按实测推算的最终沉降(mm)</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/61210</td><td rowspan=1 colspan=1>53x11.7</td><td rowspan=1 colspan=1>0.2x0.2/16</td><td rowspan=1 colspan=1>1.6/161</td><td rowspan=1 colspan=1>粘土</td><td rowspan=1 colspan=1>108</td><td rowspan=1 colspan=1>77</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/52100</td><td rowspan=1 colspan=1>52.5x11</td><td rowspan=1 colspan=1>0.2x 0.2/16</td><td rowspan=1 colspan=1>1.6/148</td><td rowspan=1 colspan=1>粘土</td><td rowspan=1 colspan=1>76</td><td rowspan=1 colspan=1>81</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/49718</td><td rowspan=1 colspan=1>42x11</td><td rowspan=1 colspan=1>0.2x 0.2/16</td><td rowspan=1 colspan=1>1.6/118</td><td rowspan=1 colspan=1>粘土</td><td rowspan=1 colspan=1>120</td><td rowspan=1 colspan=1>69</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/43076</td><td rowspan=1 colspan=1>40x10</td><td rowspan=1 colspan=1>0.2x 0.2/16</td><td rowspan=1 colspan=1>1.6/139</td><td rowspan=1 colspan=1>粘土</td><td rowspan=1 colspan=1>76</td><td rowspan=1 colspan=1>76</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/45490</td><td rowspan=1 colspan=1>58x12</td><td rowspan=1 colspan=1>0.2x 0.2/16</td><td rowspan=1 colspan=1>1.6/250</td><td rowspan=1 colspan=1>粘土</td><td rowspan=1 colspan=1>132</td><td rowspan=1 colspan=1>127</td></tr><tr><td rowspan=1 colspan=1>绍兴 XXX</td><td rowspan=1 colspan=1>6/49505</td><td rowspan=1 colspan=1>35x10</td><td rowspan=1 colspan=1>Φ0.4/12</td><td rowspan=1 colspan=1>1.45/142</td><td rowspan=1 colspan=1>粉土</td><td rowspan=1 colspan=1>55</td><td rowspan=1 colspan=1>50</td></tr><tr><td rowspan=1 colspan=1>上海 XXX</td><td rowspan=1 colspan=1>6/43500</td><td rowspan=1 colspan=1>40x9</td><td rowspan=1 colspan=1>0.2x 0.2/16</td><td rowspan=1 colspan=1>1.27/152</td><td rowspan=1 colspan=1>粘土夹砂</td><td rowspan=1 colspan=1>158</td><td rowspan=1 colspan=1>150</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/56864</td><td rowspan=1 colspan=1>46x16</td><td rowspan=1 colspan=1>Φ0.42/10</td><td rowspan=1 colspan=1>1.7/161</td><td rowspan=1 colspan=1>粘质粉土</td><td rowspan=1 colspan=1>63.7</td><td rowspan=1 colspan=1>40</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/62507</td><td rowspan=1 colspan=1>52x15</td><td rowspan=1 colspan=1>Φ0.42/10</td><td rowspan=1 colspan=1>1.7/176</td><td rowspan=1 colspan=1>粘质粉土</td><td rowspan=1 colspan=1>62</td><td rowspan=1 colspan=1>50</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/74017</td><td rowspan=1 colspan=1>62x15</td><td rowspan=1 colspan=1>Φ0.42/10</td><td rowspan=1 colspan=1>1.7/224</td><td rowspan=1 colspan=1>粘质粉土</td><td rowspan=1 colspan=1>55</td><td rowspan=1 colspan=1>50</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/62000</td><td rowspan=1 colspan=1>52x14</td><td rowspan=1 colspan=1>0.35x 0.35/17</td><td rowspan=1 colspan=1>1.5/127</td><td rowspan=1 colspan=1>粉质粘土</td><td rowspan=1 colspan=1>100</td><td rowspan=1 colspan=1>80</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/106840</td><td rowspan=1 colspan=1>84x15</td><td rowspan=1 colspan=1>0.35x 0.35/17</td><td rowspan=1 colspan=1>1.5/220</td><td rowspan=1 colspan=1>粉质粘土</td><td rowspan=1 colspan=1>100</td><td rowspan=1 colspan=1>90</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/64200</td><td rowspan=1 colspan=1>54x14</td><td rowspan=1 colspan=1>0.35x 0.35/17</td><td rowspan=1 colspan=1>1.5/135</td><td rowspan=1 colspan=1>粉质粘土</td><td rowspan=1 colspan=1>95</td><td rowspan=1 colspan=1>90</td></tr><tr><td rowspan=1 colspan=1>天津 XXX</td><td rowspan=1 colspan=1>-/82932</td><td rowspan=1 colspan=1>56x18</td><td rowspan=1 colspan=1>0.35x 0.35/12.5</td><td rowspan=1 colspan=1>1.5/155</td><td rowspan=1 colspan=1>粉质粘土</td><td rowspan=1 colspan=1>161</td><td rowspan=1 colspan=1>120</td></tr></table>

## 5.7 桩基水平承载力与位移计算

## Ⅰ 单桩基础

## 5.7.2 单桩水平承载力特征值的确定

影响单桩水平承载力和位移的因素包括桩身截面抗弯刚度、材料强度、桩侧土质条件、桩的入土深度、桩顶约束条件。如对于低配筋率的灌注桩，通常是桩身先出现裂缝，随后断裂破坏；此时，单桩水平承载力由桩身强度控制。对于抗弯性能强的桩，如高配筋率的混凝土预制桩和钢桩，桩身虽未断裂，但由于桩侧土体塑性隆起，或桩顶水平位移大大超过使用允许值，也认为桩的水平承载力达到极限状态。此时，单桩水平承载力由位移控制。由桩身强度控制和桩顶水平位移控制两种工况均受桩侧土水平抗力系数的比例系数m的影响，但是，前者受影响较小，呈 $m ^ { 1 / 5 }$ 的关系；后者受影响较大，呈m 的关系。对于受水平荷载较大的建筑桩基，应通过现场单桩水平承载力试验确定单桩水平承载力特征值。对于初设阶段和设计等级非甲级建筑桩基可通过规范所列的按桩身承载力控制的规范式（5.7.2-1）和按桩顶水平位移控制的规范式（5.7.2-2）进行计算。最后对工程桩进行静载试验检测。

## Ⅱ 群桩基础

5.7.3 建筑物的群桩基础多数为低承台，且多数带地下室，故承台侧面和地下室外墙侧面均能分担水平荷载，对于带地下室桩基受水平荷载较大时应按本规范附录 C 计算基桩、承台与地下室外墙水平抗力及位移。本条适用于无地下室，作用于承台顶面的弯矩较小的情况。本条所述群桩效应综合系数法，是以单桩水平承载力特征值 $R _ { h a }$ 为基础，考虑四种群桩效应，求得群桩综合效应系数 $\eta _ { h }$ ，单桩水平承载力特征值乘以 $\eta _ { h }$ 即得群桩中基桩的水平承载力特征值 $R _ { h }$

## 1 桩的相互影响效应系数 $\eta _ { i }$

桩的相互影响随桩距减小、桩数增加而增大，沿荷载方向的影响远大于垂直于荷载作用方向，根据 23 组双桩、25 组群桩的水平荷载试验结果的统计分析，得到相互影响系数 $\eta _ { i }$ ，见规范式（5.7.3-3）。

## 2 桩顶约束效应系数 $\eta _ { r }$

建筑桩基桩顶嵌入承台的深度较浅，为 5～10cm，实际约束状态介于铰接与固接之间。这种有限约束连接既能减小桩顶水平位移（相对于桩顶自由），又能降低桩顶约束弯矩（相对于桩顶固接），重新分配桩身弯矩。

根据试验结果统计分析表明，由于桩顶的非完全嵌固导致桩顶弯矩降低至完全嵌固理论值的 40%左右，桩顶位移较完全嵌固增大约 25%。

为确定桩顶约束效应对群桩水平承载力的影响，以桩顶自由单桩与桩顶固接单桩的桩顶位移比 $R _ { x }$ 、最大弯矩比 $R _ { M }$ 基准进行比较，确定其桩顶约束效应系数为：

当以位移控制时

$$
\eta _ { r } = \frac { 1 } { 1 . 2 5 } R _ { x }
$$

$$
R _ { x } = \frac { x _ { o } ^ { o } } { x _ { o } ^ { r } }
$$

当以强度控制时

$$
\eta _ { r } = \frac { 1 } { 0 . 4 } R _ { { \scriptscriptstyle M } }
$$

$$
R _ { _ M } = \frac { M _ { \mathrm { { m a x } } } ^ { o } } { M _ { \mathrm { { m a x } } } ^ { r } }
$$

式中 $x _ { 0 } ^ { o }$ 、 $x _ { 0 } ^ { r }$ —分别为单位水平力作用下桩顶自由、桩顶固接的桩顶水平位移；

$M _ { \mathrm { { \ m a x } } } ^ { o }$ $M _ { \mathrm { { \ m a x } } } ^ { r }$ —分别为单位水平力作用下桩顶自由的桩，其桩身最大弯矩；桩顶固接的桩，其桩顶最大弯矩。

将 $m$ 法对应的桩顶有限约束效应系数 $\eta _ { r }$ 列于规范表 5.7.3-1。

## 3 承台侧抗效应系数 $\eta _ { l }$

桩基发生水平位移时，面向位移方向的承台侧面将受到土的弹性抗力。由于承台位移一般较小，不足以使其发挥至被动土压力，因此承台侧向土抗力应采用与桩相同的方法—线弹性地基反力系数法计算。该弹性总土抗力为：

$$
\Delta R _ { _ { h l } } = x _ { _ { o a } } B _ { _ { c } } ^ { \prime } \int _ { _ { o } } ^ { h _ { c } } K _ { _ { n } } ( z ) d z
$$

按 m 法， $K _ { n } ( z ) = m z ( \mathbf { m }$ 法），则

$$
\Delta R _ { h l } = \frac { 1 } { 2 } m x _ { o a } B _ { c } ^ { \prime } h _ { c } ^ { 2 }
$$

由此得规范式（5.7.3-4）承台侧抗系数 $\eta _ { l }$ 。

## 4 承台底摩阻效应系数 $\eta _ { b }$

本规范规定，考虑地震作用且 $\mathrm { { s _ { a } / d } { \leqslant } 6 }$ 时，不计入承台底的摩阻效应，即 $\eta _ { b } { = } 0$ ；其他情况应计入承台底摩阻效应。

5 群桩中基桩的水平承载力特征值分别由规范式（5.7.3-2）和规范式（5.7.3-6）计算。5.7.5 按m法计算桩的水平承载力。桩的水平变形系数α，由桩身计算宽度 $b _ { o }$ 、桩身抗弯刚度EI 、以及土的水平抗力系数沿深度变化的比例系数m 确定， $\alpha = \sqrt [ 5 ] { \frac { m b _ { o } } { E I } }$ 。m 值，当无条件进行现场试验测定时，可采用规范表 5.7.5 的经验值。这里应指出，m 值对于同一根桩并非定值，与荷载呈非线性关系，低荷载水平下，m值较高；随荷载增加，桩侧土的塑性区逐渐扩展而降低。因此，m取值应与实际荷载、允许位移相适应。如根据试验结果求低配筋率桩的m ，应取临界荷载 $H _ { c r }$ 及对应位移 $x _ { c r }$ 按下式计算

$$
m = \frac { \left( \displaystyle \frac { H _ { c r } } { x _ { c r } } \nu _ { x } \right) ^ { \frac { 5 } { 3 } } } { b _ { o } \big ( E I \big ) ^ { \frac { 2 } { 3 } } }\tag{5.7-1}
$$

对于配筋率较高的预制桩和钢桩，则应取允许位移及其对应的荷载按上式计算m 。

根据所收集到的具有完整资料参加统计的试桩，灌注桩 114 根，相应桩径 $d = 3 0 0 \sim$ 1000mm，其中d =300～600mm占 60%；预制桩 85根。统计前，将水平承载力主要影响深度 $\left[ 2 ( d + 1 ) \right]$ 内的土层划分为 5 类，然后分别按上式（5.7-1）计算m 值。对各类土层的实测m值采用最小二乘法统计，取m值置信区间按可靠度大于 95%，即 $m = \overline { { m } } - 1 . 9 6 \sigma _ { { } _ { m } } , \sigma _ { { } _ { m } }$ 为均方差，统计经验值m值列于规范表 5.7.5。表中预制桩、钢桩的 m值系根据水平位移为10mm时求得，故当其位移小于 10mm时，m应予适当提高；对于灌注桩，当水平位移大于表列值时，则应将 m值适当降低。

## 5.8 桩身承载力与裂缝控制计算

## Ⅰ 受压桩

5.8.2、5.8.3 钢筋混凝土轴向受压桩正截面受压承载力计算，涉及以下三方面因素。

1 纵向主筋的作用。轴向受压桩的承载性状与上部结构柱相近，较柱的受力条件更为有利的是桩周受土的约束，侧阻力使轴向荷载随深度递减，因此，桩身受压承载力由桩顶下一定区段控制。纵向主筋的配置，对于长摩擦型桩和摩擦端承桩可随深度变断面或局部长度配置。纵向主筋的承压作用在一定条件下可计入桩身受压承载力。

2 箍筋的作用。箍筋不仅起水平抗剪作用，更重要的是对混凝土起侧向约束增强作用。图 5.8-1 是带箍筋与不带箍筋混凝土轴压应力—应变关系。由图看出，带箍筋的约束混凝土轴压强度较无约束混凝土提高 80%左右，且其应力—应变关系改善。因此，本规范明确规定凡桩顶 5d 范围箍筋间距不大于 100mm者，均可考虑纵向主筋的作用。

3 成桩工艺系数 $\psi _ { c }$ 。桩身混凝土的受压承载力是桩身受压承载力的主要部分，但其强度和截面变异受成桩工艺的影响。就其成桩环境、质量可控度不同，将成桩工艺系数 $\psi _ { c }$ 规定如下。 $\psi _ { c }$ 取值在原 JGJ 94-94 规范的基础上，汲取了工程试桩的经验数据，适当提高了安全度。

混凝土预制桩、预应力混凝土空心桩 ${ \psi _ { c } } \mathrm { { = } } 0 . 8 5$ ；主要考虑在沉桩后桩身常出现裂缝。

干作业非挤土灌注桩（含机钻、挖、冲孔桩、人工挖孔桩） ${ \psi _ { c } } = 0 . 9 0$

![](images/56f122cb2d43b2a3b35d642eb01d61f8b7a47b433af799684fa516fbff86b44a.jpg)  
图 5.8-1 约束与无约束混凝土应力—应变关系 (引自 Mander et al 1984)

泥浆护壁和套管护壁非挤土灌注桩、部分挤土灌注桩、挤土灌注桩 ${ \psi } _ { c } = 0 . 7 \sim 0 . 8 ;$ ；软土地区挤土灌注桩 ${ \psi } _ { c } = 0 . 6$ 。对于泥浆护壁非挤土灌注桩应视地层土质取 $\psi _ { c }$ 值，对于易塌孔的流塑状软土、松散粉土、粉砂， $\psi _ { c }$ 宜取 0.7。

## 4 桩身受压承载力计算及其 $\varXi$ 静载试验比较

本规范规定，对于桩顶以下 5d 范围箍筋间距不大于 100mm者，桩身受压承载力设计值可考虑纵向主筋按规范式（5.8.2-1）计算，否则只考虑桩身混凝土的受压承载力。对于按规范式（5.8.2-1）计算桩身受压承载力的合理性及其安全度，从所收集到的 43 根泥浆护壁后注浆钻孔灌注桩静载试验结果与桩身极限受压承载力计算值 $R _ { u }$ 进行比较，以检验桩身受压承载力计算模式的合理性和安全性（列于表 5.8-1）。其中 $R _ { u }$ 按如下关系计算：

$$
R _ { u } = \frac { 2 R _ { p } } { 1 . 3 5 }
$$

$$
R _ { _ { p } } = \psi _ { _ { c } } f _ { _ c } A _ { _ { p s } } + 0 . 9 f _ { _ y } ^ { \prime } A _ { s } ^ { \prime }
$$

其中 $R _ { p }$ 为桩身受压承载力设计值； $\psi _ { c }$ 为成桩工艺系数； $f _ { c }$ 为混凝土轴心抗压强度设计值； $f _ { y } ^ { \prime }$ 为主筋受压强度设计值； $A _ { p s }$ $A _ { s } ^ { \prime }$ 为桩身和主筋截面积，其中 $A _ { s } ^ { \prime }$ 包含后注浆钢管截面积；1.35 系数为单桩承载力特征值与设计值的换算系数（综合荷载分项系数）。

从表5.8-1 可见，虽然后注浆桩由于土的支承阻力（侧阻、端阻）大幅提高，绝大部分  
试桩未能加载至破坏，但其荷载水平是相当高的。最大加载值 $Q _ { \mathrm { m a x } }$ 与桩身受压承载力极限  
值 $R _ { u }$ 之比 $Q _ { \operatorname* { m a x } } \mathrm { ~ / ~ } R _ { u }$ 均大于 1，且无一根桩桩身被压坏。其中 4/1 桩加载值 $Q _ { \mathrm { m a x } }$ 因锚桩等原表 5.8-1 灌注桩（泥浆护壁、后注浆）桩身受压承载力计算与试验结果

<table><tr><td colspan="1" rowspan="1">工程名称</td><td colspan="1" rowspan="1">桩号</td><td colspan="1" rowspan="1">桩径d(mm)</td><td colspan="1" rowspan="1">桩长L(m)</td><td colspan="3" rowspan="1">桩端持力层</td><td colspan="1" rowspan="1">桩身砼等级</td><td colspan="1" rowspan="1">主筋</td><td colspan="1" rowspan="1">桩顶 5d 箍筋</td><td colspan="1" rowspan="1">最大加载 $\mathrm { Q } _ { \mathrm { m a x } } ( \mathrm { k N } )$ </td><td colspan="1" rowspan="1">沉降(mm)</td><td colspan="1" rowspan="1">桩身受压极限承载 $\hbar _ { B _ { u } } ( k N )$ </td><td colspan="1" rowspan="1"> $\underline { { Q } } _ { \mathrm { m a x } }$  $R _ { u }$ </td></tr><tr><td colspan="1" rowspan="4">银泰中心A座</td><td colspan="1" rowspan="1">A-S1</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="3" rowspan="1">⑨层卵</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $2 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">16.31</td><td colspan="1" rowspan="1"> $2 2 . 7 6 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="4">&gt;1.05</td></tr><tr><td colspan="1" rowspan="2">AS1-1</td><td colspan="1" rowspan="2">1100</td><td colspan="1" rowspan="2">30.0</td><td colspan="1" rowspan="2">砾、</td><td></td><td colspan="1" rowspan="2">砾</td><td colspan="1" rowspan="2">C40</td><td colspan="1" rowspan="2">10Φ22</td><td colspan="1" rowspan="2">Φ8@100</td><td colspan="1" rowspan="2"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="2">7.65</td><td colspan="1" rowspan="2">22.76x10³</td></tr><tr><td colspan="3" rowspan="2">粗砂</td></tr><tr><td colspan="1" rowspan="1">AS1-2</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">10.11</td><td colspan="1" rowspan="1"> $2 2 . 7 6 \mathrm { x } 1 0 ^ { 3 }$ </td></tr><tr><td colspan="1" rowspan="3">银泰中心B座</td><td colspan="1" rowspan="1">B-S3</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="2" rowspan="1">⑨层</td><td colspan="1" rowspan="1">层卵</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $2 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">16.70</td><td colspan="1" rowspan="1"> $2 2 . 7 6 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="3"> ${ > } 1 . 0 5$ </td></tr><tr><td colspan="1" rowspan="1">B1-14</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="1" rowspan="1">砾</td><td colspan="2" rowspan="1">、砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">10.34</td><td colspan="1" rowspan="1"> $2 2 . 7 6 \mathrm { x } 1 0 ^ { 3 }$ </td></tr><tr><td colspan="1" rowspan="1">BS1-2</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="3" rowspan="1">粗砂</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">10.62</td><td colspan="1" rowspan="1">22.76x10³</td></tr><tr><td colspan="1" rowspan="3">银泰中心C座</td><td colspan="1" rowspan="1">C-S2</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="3" rowspan="1">⑨层卵</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $2 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">18.71</td><td colspan="1" rowspan="1"> $2 2 . 7 6 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="2">&gt;1.05</td></tr><tr><td colspan="1" rowspan="1">CS1-1</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="3" rowspan="2">砾、砾粗砂</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">14.89</td><td colspan="1" rowspan="1">22.76x10³</td></tr><tr><td colspan="1" rowspan="1">S1-2</td><td colspan="1" rowspan="1">1100</td><td colspan="1" rowspan="1">30.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">13.14</td><td colspan="1" rowspan="1">22.76x10³</td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="5">北京电视中心</td><td colspan="1" rowspan="1">S1</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">27.0</td><td colspan="3" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 8 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">21.94</td><td colspan="1" rowspan="1"> $1 9 . 0 1 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S2</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">27.0</td><td colspan="3" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 8 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">27.38</td><td colspan="1" rowspan="1"> $1 9 . 0 1 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S3</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">27.0</td><td colspan="3" rowspan="3">⑦层卵砾、砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 8 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">24.78</td><td colspan="1" rowspan="1"> $1 9 . 0 1 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">S4</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">27.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $\mathrm { 1 4 x 1 0 } ^ { 3 }$ </td><td colspan="1" rowspan="1">25.81</td><td colspan="1" rowspan="1">12.40x103</td><td colspan="1" rowspan="1">&gt;1.13</td></tr><tr><td colspan="1" rowspan="1">S6</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">27.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 6 . 8 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">29.86</td><td colspan="1" rowspan="1">12.40x10³</td><td colspan="1" rowspan="1">&gt;1.35</td></tr><tr><td colspan="1" rowspan="3">财富中心一期公寓</td><td colspan="1" rowspan="1">22#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">24.6</td><td colspan="1" rowspan="2">⑦层卵</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.8x103</td><td colspan="1" rowspan="1">12.32</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">21#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">24.6</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.8x103</td><td colspan="1" rowspan="1">12.17</td><td colspan="1" rowspan="1">11.39x103</td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">59#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">24.6</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.8x10³</td><td colspan="1" rowspan="1">14.98</td><td colspan="1" rowspan="1"> $1 1 . 3 9 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="3">财富中心二期办公楼</td><td colspan="1" rowspan="1">64#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">25.2</td><td colspan="1" rowspan="3">⑦层卵砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.7x103</td><td colspan="1" rowspan="1">17.30</td><td colspan="1" rowspan="1">11.39x103</td><td colspan="4" rowspan="1">&gt;1.11</td></tr><tr><td colspan="1" rowspan="1">1#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">25.2</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.7x103</td><td colspan="1" rowspan="1">16.12</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.11</td></tr><tr><td colspan="1" rowspan="1">127#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">25.2</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.7x103</td><td colspan="1" rowspan="1">16.34</td><td colspan="1" rowspan="1">11.39x103</td><td colspan="4" rowspan="1">&gt;1.11</td></tr><tr><td colspan="1" rowspan="3">财富中心二期公寓</td><td colspan="1" rowspan="1">402#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">21.0</td><td colspan="1" rowspan="3">⑦层卵砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x10³</td><td colspan="1" rowspan="1">18.60</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="1">340#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">21.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x10³</td><td colspan="1" rowspan="1">14.35</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="1">93#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">21.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x103</td><td colspan="1" rowspan="1">12.64</td><td colspan="1" rowspan="1">11.39x103</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="3">财富中心酒店</td><td colspan="1" rowspan="1">16#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">22.0</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x103</td><td colspan="1" rowspan="1">13.72</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="1">148#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">22.0</td><td colspan="1" rowspan="2">⑦层卵砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x103</td><td colspan="1" rowspan="1">14.27</td><td colspan="1" rowspan="1">11.39x10³</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="1">226#</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">22.0</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ18</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">13.0x103</td><td colspan="1" rowspan="1">13.66</td><td colspan="1" rowspan="1">11.39x103</td><td colspan="4" rowspan="1">&gt;1.05</td></tr><tr><td colspan="1" rowspan="9">首都国际机场航站楼</td><td colspan="1" rowspan="1">NB-T</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">30.8</td><td colspan="1" rowspan="2"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 6 . 0 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">37.43</td><td colspan="1" rowspan="1">19.89x10³</td><td colspan="4" rowspan="1">&gt;1.26</td></tr><tr><td colspan="1" rowspan="1">NB-T</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">41.8</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">28.0x103</td><td colspan="1" rowspan="1">53.72</td><td colspan="1" rowspan="1">19.89x103</td><td colspan="4" rowspan="1">&gt;1.57</td></tr><tr><td colspan="1" rowspan="1">NB-T</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">30.8</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">18.0x103</td><td colspan="1" rowspan="1">37.65</td><td colspan="1" rowspan="1">11.70103</td><td colspan="4" rowspan="1"></td></tr><tr><td colspan="1" rowspan="1">NC-T</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">25.5</td><td colspan="1" rowspan="3">粉砂、粉土</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">12.8x103</td><td colspan="1" rowspan="1">43.50</td><td colspan="1" rowspan="1">18.30x10³</td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">NC-T</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">25.5</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">16.0x10³</td><td colspan="1" rowspan="1">68.44</td><td colspan="1" rowspan="1">11.70x10³</td><td colspan="4" rowspan="1">&gt;1.13</td></tr><tr><td colspan="1" rowspan="1">ND-T</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">27.65</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">10Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">14.4x103</td><td colspan="1" rowspan="1">62.33</td><td colspan="1" rowspan="1">11.70x10³</td><td colspan="4" rowspan="1">&gt;1.23</td></tr><tr><td colspan="1" rowspan="1">ND-T</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">38.65</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">24.5x10³</td><td colspan="1" rowspan="1">61.03</td><td colspan="1" rowspan="1">19.89x10³</td><td colspan="4" rowspan="1">&gt;1.03</td></tr><tr><td colspan="1" rowspan="1">ND-T</td><td colspan="1" rowspan="1">1000</td><td colspan="1" rowspan="1">27.65</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">20.0x103</td><td colspan="1" rowspan="1">67.56</td><td colspan="1" rowspan="1">19.39x103</td><td colspan="4" rowspan="1">&gt;1.40</td></tr><tr><td colspan="1" rowspan="1">ND-T</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">38.65</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">12Φ22</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">18.0x10³</td><td colspan="1" rowspan="1">69.27</td><td colspan="1" rowspan="1">12.91x10³</td><td colspan="4" rowspan="1">&gt;1.42</td></tr><tr><td colspan="1" rowspan="8">中央电视台</td><td colspan="1" rowspan="1">TP-A1</td><td colspan="1" rowspan="1">1200</td><td colspan="1" rowspan="1">51.70</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">24Φ25</td><td colspan="1" rowspan="1">Φ10@100</td><td colspan="1" rowspan="1"> $3 3 . 0 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">21.78</td><td colspan="1" rowspan="1"> $2 9 . 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">TP-A2</td><td colspan="1" rowspan="1">1200</td><td colspan="1" rowspan="1">51.70</td><td colspan="1" rowspan="2"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">24Φ25</td><td colspan="1" rowspan="1">Φ10@100</td><td colspan="1" rowspan="1">30.0x103</td><td colspan="1" rowspan="1">31.44</td><td colspan="1" rowspan="1"> $2 9 . 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.03</td></tr><tr><td colspan="1" rowspan="1">TP-A3</td><td colspan="1" rowspan="1">1200</td><td colspan="1" rowspan="1">53.40</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">24Φ25</td><td colspan="1" rowspan="1">Φ10@100</td><td colspan="1" rowspan="1"> $3 3 . 0 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">18.78</td><td colspan="1" rowspan="1"> $2 9 . 4 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">TP-B2</td><td colspan="1" rowspan="1">1200</td><td colspan="1" rowspan="1">33.40</td><td colspan="1" rowspan="2">中粗砂、卵</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">24Φ25</td><td colspan="1" rowspan="1">Φ10@100</td><td colspan="1" rowspan="1">33.0x103</td><td colspan="1" rowspan="1">14.50</td><td colspan="1" rowspan="1">29.4x103</td><td colspan="4" rowspan="1">&gt;1.12</td></tr><tr><td colspan="1" rowspan="1">TP-B3</td><td colspan="1" rowspan="1">1200</td><td colspan="1" rowspan="1">33.40</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">24Φ25</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">35.0x103</td><td colspan="1" rowspan="1">21.80</td><td colspan="1" rowspan="1">29.4x103</td><td colspan="4" rowspan="1">&gt;1.19</td></tr><tr><td colspan="1" rowspan="1">TP-C1</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">23.40</td><td colspan="1" rowspan="1">砾</td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">17.6x103</td><td colspan="1" rowspan="1">18.50</td><td colspan="1" rowspan="1">13.0x10³</td><td colspan="4" rowspan="1">&gt;1.35</td></tr><tr><td colspan="1" rowspan="1">TP-C2</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">22.60</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1"> $1 7 . 6 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="1" rowspan="1">18.65</td><td colspan="1" rowspan="1"> $1 3 . 0 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.35</td></tr><tr><td colspan="1" rowspan="1">TP-C3</td><td colspan="1" rowspan="1">800</td><td colspan="1" rowspan="1">22.60</td><td colspan="1" rowspan="1"></td><td colspan="1" rowspan="1">C40</td><td colspan="1" rowspan="1">16Φ20</td><td colspan="1" rowspan="1">Φ8@100</td><td colspan="1" rowspan="1">17.6x10³</td><td colspan="1" rowspan="1">18.14</td><td colspan="1" rowspan="1"> $1 3 . 0 \mathrm { x } 1 0 ^ { 3 }$ </td><td colspan="4" rowspan="1">&gt;1.35</td></tr></table>

因未达 $Q _ { u }$ 值。

以上计算与试验结果说明三个问题：一是影响混凝土受压承载力的成桩工艺系数，对于泥浆护壁非挤土桩一般取 ${ \psi } _ { c } = 0 . 8$ 是合理的；二是在桩顶 5d 范围箍筋加密情况下计入纵向主筋承载力是合理的，同时可使混凝土受侧向约束而提高轴向承载力；三是按本规范公式计算桩身受压承载力的安全系数高于由土的支承阻力确定的单桩承载力特征值安全系数K=2，桩身承载力的安全可靠性处于合理水平。

这里应强调说明一个问题，在工程实践中常见有静载试验中桩头被压坏的现象，其实这是试桩桩头处理不当所致。试桩桩头未按现行行业标准《建筑基桩检测技术规范》（JGJ106）规定进行处理，如：桩顶千斤顶接触不平整引起应力集中；桩顶混凝土再处理后强度过低；桩顶未加钢板围裹或未设箍筋等，由此导致桩头先行破坏。很明显，这种由于试验处置不当而引发无法真实评价单桩承载力的现象是应该而且完全可以杜绝的。

5.8.4 关于桩身稳定系数。工程实践中，桩身处于土体内，一般不会出现压曲失稳问题，但下列两种情况应考虑桩身稳定系数确定桩身受压承载力，即将按规范第 5.8.2 条计算的桩身受压承载力乘以稳定系数 $\varphi$ 。一是桩的自由长度较大（这种情况只见于少数构筑物桩基）、桩周围为可液化土；二是桩周围为超软弱土，即土的不排水抗剪强度小于 $1 0 k P a$ 。当桩的计算长度与桩径比 $l _ { c } / d > 7 . 0$ 时要按规范表 5.8.4-2 确定 $\varphi$ 值。而桩的计算长度 $l _ { c }$ 与桩顶、桩端约束条件有关， $l _ { c }$ 的具体确定方法按规范表 5.8.4-1 规定执行。

## Ⅱ 抗拔桩

5.8.7、5.8.8 对于抗拔桩桩身正截面设计应满足受拉承载力，同时应按裂缝控制等级，进行裂缝控制计算。

## 1 桩身承载力设计

规范式（5.8.7）中预应力筋的受拉承载力 $f _ { p y } A _ { p y }$ ，由于目前工程实践中多数为非预应力抗拔桩，故该项承载力为零。近来较多工程的将预应力混凝土空心桩用于抗拔桩，此时桩顶与承台连接系通过桩顶管中埋设吊筋浇注混凝土芯，此时应确保加芯的抗拔承载力。对抗拔灌注桩施加预应力，由于构造、工艺较复杂，实践中应用不多，仅限于单桩承载力要求高的条件。从目前既有工程应用情况看，预应力灌注桩要处理好两个核心问题，一是无粘结预应力筋在桩身下部的锚固：宜于端部加锚头，并剥掉 2m长左右塑料套管，以确保端头有效锚固。二是张拉锁定，有二种模式，一种是于桩顶预埋张拉锁定垫板，桩顶张拉锁定；另一种是在承台浇注预留张拉锁定平台，张拉锁定后，第二次浇注承台锁定锚头部分。

## 2 裂缝控制

首先根据规范第 3.5 节耐久性规定，参考现行《混凝土结构设计规范》（GB 50010），按环境类别和腐蚀性介质弱、中、强等级诸因素划分抗拔桩裂缝控制等级，对于不同裂缝控制等级桩基采取相应措施。对于严格要求不出现裂缝的一级和一般要求不出现裂缝的二级裂缝控制等级基桩，宜设预应力筋；对于允许出现裂缝的三级裂缝控制等级基桩，应按荷载效应标准组合计算裂缝最大宽度 $w _ { \mathrm { m a x } }$ ，使其不超过裂缝宽度限值，即 $w _ { \mathrm { m a x } } \leq w _ { \mathrm { l i m } }$ 0

## Ⅲ 受水平作用桩

5.8.10 当桩处于成层土中且土层刚度相差大时，水平地震作用下，软硬土层界面处的剪力和弯距将出现突增，这是基桩震害的主要原因之一。因此，应采用地震反应的时程分析方法分析软硬土层界面处的地震作用效应，进而采取相应的措施。

## 5.9 承台计算

## Ⅰ 受弯计算

5.9.1 本条对桩基承台的弯矩及其正截面受弯承载力和配筋的计算原则作出规定。

5.9.2 本条对柱下独立桩基承台的正截面弯矩设计值的取值计算方法系依据承台的破坏试验资料作出规定。上世纪 80 年代以来，同济大学、郑州工业大学（郑州工学院）、中国石化总公司、洛阳设计院等单位进行的大量模型试验表明，柱下多桩矩形承台呈“梁式破坏”，即弯曲裂缝在平行于柱边两个方向交替出现，承台在两个方向交替呈梁式承担荷载（见图5.9-1），最大弯矩产生在平行于柱边两个方向的屈服线处。利用极限平衡原理导得柱下多桩矩形承台两个方向的承台正截面弯矩为规范式(5.9.2-1)、(5.9.2-2)。

![](images/77c9272f39bca47901fa9e664e1dabfb2dd9a1bb403a9786f24d40118a94d2de.jpg)

![](images/dfbe97dcc19a76408ea529953ac568387b503fab5c24539e2fd9eaa82bc82824.jpg)

![](images/93f54fcb23203c31f3d54d35ab4118f0c9e468c9c1860276ab4daff7ce917166.jpg)

![](images/137ad92705183be4808843a1150ede0e322cd296d312962d9dc72b1c43aa219a.jpg)  
图 5.9-1 承台破坏模式  
(a)四桩承台； (b) 等边三桩承台  
(c)等边三桩承台；(d)等腰三桩承台

对柱下三桩三角形承台进行的模型试验，其破坏模式也为“梁式破坏”。由于三桩承台的钢筋一般均平行于承台边呈三角形配置，因而等边三桩承台具有代表性的破坏模式见图5.9-1（b），可利用钢筋混凝土板的屈服线理论按机动法基本原理推导，得通过柱边屈服曲线的等边三桩承台正截面弯矩计算公式：

$$
\mathrm { M } \mathrm { = } \frac { N _ { \mathrm { m a x } } } { 3 } ( s _ { a } - \frac { \sqrt { 3 } } { 2 } c )\tag{5.9-1}
$$

由图 5.9-1 (c)的等边三桩承台最不利破坏模式，可得另一公式：

$$
\mathrm { \sf M } = \frac { N _ { \mathrm { m a x } } } { 3 } s _ { a }\tag{5.9-2}
$$

考虑到图 5.9-1(b)的屈服线产生在柱边，过于理想化，而图 5.9-1(c)的屈服线未考虑柱的约束作用，其弯矩偏于安全。根据试件破坏的多数情况采用(5.9-1)、(5.9-2)两式的平均值作为本规范的弯矩计算公式，即得到规范式(5.9.2-3)

对等腰三桩承台，其典型的屈服线基本上都垂直于等腰三桩承台的两个腰，试件通常在长跨发生弯曲破坏，其屈服线见图 5.9-1 (d)。按梁的理论可导出承台正截面弯矩的计算公式：

当屈服线通过柱中心时

$$
{ \bf M } _ { 1 } \mathrm { = } \mathrm { \small ~ \displaystyle \frac { \partial \cal N _ { \mathrm { \scriptsize ~ m a x } } } { \partial \mathrm { \scriptsize ~ 3 } } } s _ { a }\tag{5.9-3}
$$

当屈服线通过柱边时

$$
M _ { \mathrm { 2 } } = \frac { N _ { \mathrm { m a x } } } { 3 } ( \alpha s _ { a } - \frac { 1 . 5 } { \sqrt { 4 - \alpha ^ { 2 } } } c _ { 2 } )\tag{5.9-4}
$$

公式(5.9-3)未考虑柱的约束影响，偏于安全；而公式（5.9-4）又不够安全，因而本规范采用该两式的平均值确定等腰三桩承台的正截面弯矩，即规范式（5.9.2-4）、（5.9.2-5）。

上述关于三桩承台计算的 M 值均指通过承台形心与相应承台边正交截面的弯矩设计值，因而可按此相应宽度采用三向均匀配筋。

## 5.9.3 本条对箱形承台和筏形承台的弯矩计算原则进行规定

1 对箱形承台及筏形承台的弯矩宜按地基－桩－承台－上部结构共同作用的原理分析计算。这是考虑到结构的实际受力情况具有共同作用的特性，因而分析计算应反映这一特性。

2 对箱形承台，当桩端持力层为基岩、密实的碎石类土、砂土且深厚均匀时；当上部结构为剪力墙或当上部结构为框架－核心筒结构且按变刚度调平原则布桩时，由于基础各部分的沉降变形较均匀，桩顶反力分布较均匀，整体弯矩较小，因而箱形承台顶、底板可仅考虑局部弯矩作用进行计算、忽略基础的整体弯矩，但需在配筋构造上采取措施承受实际上存在的一定数量的整体弯矩。

3 对筏形承台，当桩端持力层深厚坚硬、上部结构刚度较好，且柱荷载及柱间距变化不超过 20％时，或当上部结构为框架－核心筒结构且按变刚度调平原则布桩时,由于基础各部分的沉降变形均较均匀，整体弯矩较小，因而可仅考虑局部弯矩作用进行计算，忽略基础的整体弯矩，但需在配筋构造上采取措施承受实际上存在的一定数量的整体弯矩。

5.9.4 本条对柱下条形承台梁的弯矩计算方法根据桩端持力层情况不同，规定可按下列两种方法计算。

1 按弹性地基梁（地基计算模型应根据地基土层特性选取）进行分析计算，考虑桩、柱垂直位移对承台梁内力的影响。

2 当桩端持力层深厚较硬且桩柱轴线不重合时，可将桩视为不动铰支座，采用结构力学方法，按连续梁计算。

5.9.5 本条对砌体墙下条形承台梁的弯矩和剪力计算方法规定可按倒置弹性地基梁计算。将承台上的砌体墙视为弹性半无限体，根据弹性理论求解承台梁上的荷载，进而求得承台梁的弯矩和剪力。为方便设计，附录 G 已列出承台梁不同位置处的弯矩和剪力计算公式。对于承台上的砌体墙，尚应验算桩顶以上部分砌体的局部承压强度，防止砌体发生压坏。

## II 受冲切计算

## 5.9.7 本条对桩基承台受柱（墙）冲切承载力的计算方法作出规定：

1 根据冲切破坏的试验结果进行简化计算，取冲切破坏锥体为自柱（墙）边或承台变阶处至相应桩顶边缘连线所构成的截锥体。锥体斜面与承台底面之夹角不小于 $4 5 ^ { \circ }$ 0

2 对承台受柱的冲切承载力按公式（5.9.7-1）～（5.9.7-3）计算。依据现行国家标准《混凝土结构设计规范》（GB 50010），对冲切系数作了调整。对混凝土冲切破坏承载力由$0 . 6 \mathrm { f _ { t } u _ { m } h _ { o } }$ 提高至 $0 . 7 \mathrm { f _ { t } u _ { m } h _ { o } }$ ，即冲切系数 $\beta _ { 0 }$ 提高了 16.7%，故本规范将其表达式 $\beta _ { 0 } = 0 . 7 2 /$ $( \lambda + 0 . 2 )$ 调整为 $\beta _ { \mathfrak { n } } { = } 0 . 8 4 / \ ( \ \lambda + 0 . 2 )$

3 关于最小冲跨比取值，由原 $\lambda = 0 . 2$ 调整为 $\lambda = 0 . 2 5$ ，λ满足 0.25～1.0。

根据现行《混凝土结构设计规范》（GB 50010）的新规定，需考虑承台受冲切承载力截面高度影响系数 $\beta _ { h p }$

必须强调对圆柱及圆桩计算时应将其截面换算成方柱或方桩，即取换算柱截面边长bc=0.8dc(dc 为圆柱直径)，换算桩截面边长 $ { \mathrm { b p } } { = } 0 . 8 \mathrm { d }$ ，以确定冲切破坏锥体。

5.9.8 本条对承台受柱冲切破坏锥体以外基桩的冲切承载力的计算方法作出规定，这些规定与《建筑桩基技术规范》JGJ94-94 的计算模式相同。同时按现行《混凝土结构设计规范》（GB50010）规定，对冲切系数 $\beta _ { 0 }$ 进行调整，并增加受冲切承载力截面高度影响系数 $\beta _ { h p }$

## III 受剪计算

5.9.9 本条对柱（墙）下桩基承台斜截面的受剪承载力计算作出规定。由于剪切破坏面通常发生在柱边（墙边）与桩边连线形成的贯通承台的斜截面处，因而受剪计算斜截面取在柱边处。当柱（墙）承台悬挑边有多排基桩时，应对多个斜截面的受剪承载力进行计算。

5.9.10 柱下独立桩基承台的斜截面受剪承载力的计算：

1 斜截面受剪承载力的计算公式是以《建筑桩基技术规范》JGJ94-94 计算模式为基础，根据现行《混凝土结构设计规范》（GB 50010）规定，斜截面受剪承载力由按混凝土受压强度设计值改为按受拉强度设计值进行计算，作了相应调整。即由原承台剪切系数 $\mathrm { a } = 0 . 1 2 /$ （λ+0.3）（0.3≤λ<1.4）、α＝0.20/（λ+1.5）（1.4≤λ<3.0）调整为 $\mathrm { ~ a ~ } = 1 . 7 5 / \mathrm { ~ ( ~ } \lambda + 1 )$ （0.25≤λ≤3.0）。 最小剪跨比取值由 $\lambda = 0 , 3$ 调整为 $\lambda = 0 , 2 5$

2 对柱下阶梯形和锥形、矩形承台斜截面受剪承载力计算时的截面计算有效高度和宽度的确定作出相应规定，与《建筑桩基技术规范》JGJ94-94 规定相同。

5.9.11 本条对梁板式筏形承台的梁的受剪承载力计算作出规定，求得各计算斜截面的剪力设计值后，其受剪承载力可按现行《混凝土结构设计规范》（GB 50010）的有关公式进行计算。

5.9.12 本条对配有箍筋但未配弯起钢筋的砌体墙下条形承台梁，规定其斜截面的受剪承载力可按公式（5.9.12）计算。该公式来源于《混凝土结构设计规范》（GB 50007-2002）。

5.9.13 本条对配有箍筋和弯起钢筋的砌体墙下条形承台梁，规定其斜截面的受剪承载力可

按规范公式（5.9.13）计算，该公式来源同上。

5.9.14 本条对配有箍筋但未配弯起钢筋的柱下条形承台梁，由于梁受集中荷载，故规定其斜截面的受剪承载力可按规范公式（5.9.14）计算，该公式来源同上。

## IV 局部承压计算

5.9.15 承台混凝土强度等级低于柱或桩的混凝土强度等级时，应按现行《混凝土结构设计规范》（GB 50010）的规定验算柱下或桩顶承台的局部受压承载力，避免承台发生局部受压破坏。

## V 抗震验算

5.9.16 对处于抗震设防区的承台受弯、受剪、受冲切承载力进行抗震验算时，应根据现行《建筑抗震设计规范》（GB 50011），将上部结构传至承台顶面的地震作用效应乘以相应的调整系数；同时将承载力除以相应的抗震调整系数γ ，予以提高。

# 6 灌注桩基础施工

## 6.2 一般规定

6.2.l 在岩溶发育地区采用冲、钻孔桩应适当加密勘察钻孔。在较复杂的岩溶地段施工时经常会发生偏孔、掉钻、卡钻及泥浆流失等情况，所以应在施工前制定出相应的处理方案。

人工挖孔桩在地质、施工条件较差时，难以保证施工人员的安全工作条件，特别是遇有承压水、流动性淤泥层、流砂层时，易引发安全和质量事故，因此不得选用此种工艺。

6.2.3 当很大深度范围内无良好持力层时的摩擦桩，应按设计桩长控制成孔深度。当桩较长且桩端置于较好持力层时，应以确保桩端置于较好持力层作主控标准。

## 6.3泥浆护壁成孔灌注桩

6.3.2 清孔后要求测定的泥浆指标有三项，即比重、含砂率和粘度。它们是影响混凝土灌注质量的主要指标。

6.3.9 灌注混凝土之前孔底沉渣厚度指标规定端承型桩≤50mm，摩擦型桩≤100mm，首先这是多年灌注桩的施工经验；其二，近年对于桩底不同沉渣厚度的试桩结果表明，沉渣厚度大小不仅影响端阻力的发挥，而且也影响侧阻力的发挥值。这是近年来灌注桩承载性状的重要发现之一，故对原规范关于摩擦桩沉渣厚度≤300mm作修订。

6.3.18～6.3.24 旋挖钻机重量较大、机架较高、设备较昂贵，保证其安全作业很重要。强调其作业的注意事项，这是总结近几年的施工经验后得出的。

6.3.25 旋挖钻机成孔，孔底沉渣（虚土）厚度较难控制，目前积累的工程经验表明，采用旋挖钻机成孔时，应采用清孔钻头进行清渣清孔，并采用桩端后注浆工艺保证桩端承载力。

6.3.27 细骨料宜选用中粗砂,是根据全国多数地区的使用经验和条件制订，少数地区若无中粗砂而选用其他砂，可通过试验进行选定,也可用合格的石屑代替。

6.3.30 条文中规定了最小的埋管深度宜为 2\~6m，是为了防止导管拔出混凝土面造成断桩事故，但埋管也不宜太深，以免造成埋管事故。

## 6.4长螺旋钻孔压灌桩

6.4.1\~6.4.13 长螺旋钻孔压灌桩成桩工艺是国内近年开发且使用较广的一种新工艺，适用于地下水位以上的粘性土、粉土、素填土、中等密实以上的砂土, 属非挤土成桩工艺，该工艺有穿透力强、低噪音、无振动、无泥浆污染、施工效率高、质量稳定等特点。

长螺旋钻孔压灌桩成桩施工时，为提高混凝土的流动性，一般宜掺入粉煤灰。每方混凝土的粉煤灰掺量宜为 70-90kg,坍落度应控制在 160\~200mm，这主要是考虑保证施工中混合料的顺利输送。坍落度过大，易产生泌水、离析等现象，在泵压作用下，骨料与砂浆分离，导致堵管。坍落度过小，混合料流动性差，也容易造成堵管。另外所用粗骨料石子粒径不宜大于 30mm。

长螺旋钻孔压灌桩成桩，应准确掌握提拔钻杆时间，钻至预定标高后，开始泵送混凝土，管内空气从排气阀排出，待钻杆内管及输送软、硬管内混凝土达到连续时提钻。若提钻时间较晚，在泵送压力下钻头处的水泥浆液被挤出，容易造成管路堵塞。应杜绝在泵送混凝土前提拔钻杆，以免造成桩端处存在虚土或桩端混合料离析、端阻力减小。提拔钻杆中应连续泵料，特别是在饱和砂土、饱和粉土层中不得停泵待料，避免造成混凝土离析、桩身缩径和断桩，目前施工多采用商品混凝土或现场用两台 $0 . 5 \mathrm { m } ^ { 3 }$ 的强制式搅拌机拌制。

灌注桩后插钢筋笼工艺近年有较大发展，插笼深度提高到目前 20\~30m，较好地解决了地下水位以下压灌桩的配筋问题。但后插钢筋笼的导向问题没有得到很好地解决，施工时应注意根据具体条件采取综合措施控制钢筋笼的垂直度和保护层有效厚度。

## 6.5沉管灌注桩和内夯沉管灌注桩

振动沉管灌注成桩若混凝土坍落度过大，将导致桩顶浮浆过多，桩体强度降低。

## 6.6干作业成孔灌注桩

人工挖孔桩在地下水疏干状态不佳时，对桩端及时采用低水混凝土封底是保证桩基础承载力的关键之一。

## 6.7 灌注桩后注浆

灌注桩桩底后注浆和桩侧后注浆技术具有以下特点：一是桩底注浆采用管式单向注浆阀，有别于构造复杂的注浆预载箱、注浆囊、U 形注浆管，实施开敞式注浆，其竖向导管可与桩身完整性声速检测兼用，注浆后可代替纵向主筋；二是桩侧注浆是外置于桩土界面的弹性注浆管阀，不同于设置于桩身内的袖阀式注浆管，可实现桩身无损注浆。注浆装置安装简便、成本较低、可靠性高，适用于不同钻具成孔的锥形和平底孔型。

6.7.1 灌注桩后注浆(Cast-in-place pile post grouting-简写 PPG)是灌注桩的辅助工法。该技术旨在通过桩底桩侧后注浆固化沉渣(虚土)和泥皮，并加固桩底和桩周一定范围的土体，以大幅提高桩的承载力，增强桩的质量稳定性，减小桩基沉降。对于干作业的钻、挖孔灌注桩，经实践表明均取得良好成效。故本规定适用于除沉管灌注桩外的各类钻、挖、冲孔灌注桩。该技术目前已应用于全国二十多个省市的数以千计的桩基工程中。

6.7.2 桩底后注浆管阀的设置数量应根据桩径大小确定，最少不少于 2 根,对于 d＞1200mm桩应增至 3 根。目的在于确保后注浆浆液扩散的均匀对称及后注浆的可靠性。桩侧注浆断面间距视土层性质、桩长、承载力增幅要求而定，宜为 6\~12m。

6.7.4\~6.7.5 浆液水灰比是根据大量工程实践经验提出的。水灰比过大容易造成浆液流失,降低后注浆的有效性，水灰比过小会增大注浆阻力，降低可注性，乃至转化为压密注浆。因此，水灰比的大小应根据土层类别、土的密实度、土是否饱和诸因素确定。当浆液水灰比不超过0.5 时，加入减水、微膨胀等外加剂在于增加浆液的流动性和对土体的增强效应。确保最佳注浆量是确保桩的承载力增幅达到要求的重要因素，过量注浆会增加不必要的消耗，应通过试注浆确定。这里推荐的用于预估注浆量公式是以大量工程经验确定有关参数推导提出的。关于注浆作业起始时间和顺序的规定是大量工程实践经验的总结, 对于提高后注浆的可靠性和有效性至关重要。

6.7.6\~6.7.9 规定终止注浆的条件是为了保证后注浆的预期效果及避免无效过量注浆。采用间歇注浆的目的是通过一定时间的休止使已压入浆提高抗浆液流失阻力，并通过调整水灰比消除规定中所述的两种不正常现象。实践过程曾发生过高压输浆管接口松脱或爆管而伤人的事故，因此，操作人员应采取相应的安全防护措施。

## 7 混凝土预制桩与钢桩的施工

## 7.1 混凝土预制桩的制作

7.1.3 预制桩在锤击沉桩过程中要出现拉应力，对于受水平、上拔荷载桩桩身拉应力是不可避免的，故按现行《混凝土结构工程施工质量验收规范》（GB 50204）的规定，同一截面的主筋接头数量不得超过主筋数量的 50%，相邻主筋接头截面的距离应大于 $3 5 \mathrm { d _ { g } }$

7.1.4 钢筋骨架允许偏差表中项次(7)和(8)应予强调。按以往经验，如制作时质量控制不严，造成主筋距桩顶面过近，甚至与桩顶齐平，在锤击时桩身容易产生纵向裂缝，被迫停锤。网片位置不准，往往也会造成桩顶被击碎事故。

7.1.5 桩尖停在硬层内接桩，如电焊连接耗时较长，桩周摩阻得到恢复，使进一步锤击发生困难。对于静力压桩，则沉桩更困难，甚至压不下去。若采用机械式快速接头，则可避免这种情况。

7.1.8 根据实践经验，凡达强度与龄期的预制桩大都能顺利打入土中，很少打裂；而仅满足强度不满足龄期的预制桩打裂或打断的比例较大。为使沉桩顺利进行，应做到强度与龄期双控。

## 7.3混凝土预制桩的接桩

管桩接桩有焊接、法兰连接和机械快速连接三种方式。本规范对不同连接方式的技术要点和质量控制环节作出相应规定，以避免以往工程实践中常见的由于接桩质量问题导致沉桩过程由于锤击拉应力和土体上涌接头被拉断的事故。

## 7.4 锤击沉桩

7.4.3 桩帽或送桩帽的规格应与桩的断面相适应,太小会将桩顶打碎,太大易造成偏心锤击。插桩应控制其垂直度，才能确保沉桩的垂直度，重要工程插桩均应采用二台经纬仪从两个方向控制垂直度。

7.4.4 沉桩顺序是沉桩施工方案的一项重要内容。以往施工单位不注意合理安排沉桩顺序造成事故的事例很多，如桩位偏移、桩体上涌、地面隆起过多、建筑物破坏等。

7.4.5 本条所规定的停止锤击的控制原则适用于一般情况，实践中也存在某些特例。如软土中的密集桩群，由于大量桩沉入土中产生挤土效应，对后续桩的沉桩带来困难，如坚持按设计标高控制很难实现。按贯入度控制的桩，有时也会出现满足不了设计要求的情况。对于重要建筑，强调贯入度和桩端标高均达到设计要求，即实行双控是必要的。因此确定停锤标准是较复杂的，宜借鉴经验与通过静载试验综合确定停锤标准。

7.4.8 本条列出的一些减少打桩对邻近建筑物影响的措施是对多年实践经验的总结。如某工程，未采取任何措施沉桩地面隆起达 15\~50cm，采用予钻孔措施地面隆起则降为 2\~10 cm。控制打桩速率减少挤土隆起也是有效措施之一。对于经检测，确有桩体上涌的情况，应实施复打。具体用哪一种措施要根据工程实际条件，综合分析确定，有时可同时采用几种措施。即使采取了措施，也应加强监测。

## 7.6 钢桩（钢管桩、H 型桩及其他异型钢桩）施工

## Ⅰ 钢桩的制作

7.6.3 钢桩制作偏差不仅要在制作过程控制，运到工地后在施打前还应检查，否则沉桩时会发生困难，甚至成桩失败。这是因为出厂后在运输或堆放过程中会因措施不当而造成桩身局部变形。此外，出厂成品均为定尺钢桩，而实际施工时都是由数根焊接而成，但不正好是定尺桩的组合，多数情况下，最后一节为非定尺桩，这就要进行切割。因此要对切割后的节段及拼接后的桩进行外形尺寸检验。

## Ⅱ 钢桩的焊接

7.6.5 焊接是钢桩施工中的关键工序，必须严格控制质量。如焊丝不烘干，会引起烧焊时含氢量高，使焊缝容易产生气孔而降低其强度和韧性，因而焊丝必须在 200\~300℃温度下烘干2 小时。据有关资料,未烘干的焊丝其含氢量为 12mL/100gm,经过 300℃温度烘干 2 小时后,减少到 9.5mL/100gm。

现场焊接受气候的影响较大，雨天烧焊时，由于水分蒸发会有大量氢气混入焊缝内形成气孔。大于 10m/s 的风速会使自保护气体和电弧火焰不稳定。雨天或刮风条件下施工，必须采取防风避雨措施,否则质量不能保证。

焊缝温度未冷却到一定温度就锤击，易导致焊缝出现裂缝。浇水骤冷更易使之发生脆裂。因此，必须对冷却时间予以限定且要自然冷却。有资料介绍，1 分钟停歇,母材温度即降至300℃,此时焊缝强度可以经受锤击压力。

外观检查和无破损检验是确保焊接质量的重要环节。超声或拍片的数量应视工程的重要程度和焊接人员的技术水平而定，这里提供的数量，仅是一般工程的要求。还应注意检验应实行随机抽样。

7.6.6 H 型钢桩或其他薄壁钢桩不同于钢管桩,其断面与刚度本来很小，为保证原有的刚度和强度不致因焊接而削弱，一般应加连接板。

## Ⅲ 钢桩的运输和堆存

7.6.7 钢管桩出厂时，两端应有防护圈，以防坡口受损；对H型桩，因其刚度不大，若支点不合理，堆放层数过多，均会造成桩体弯曲，影响施工。

## Ⅵ 钢桩的沉桩

7.6.9 钢管桩内取土，需配以专用抓斗，若要穿透砂层或硬土层，可在桩下端焊一圈钢箍以增强穿透力，厚度为 8\~12mm，但需先试沉桩，方可确定采用。

7.6.10 H型钢桩，其刚度不如钢管桩，且两个方向的刚度不一，很容易在刚度小的方向发生失稳，因而要对锤重予以限制。如在刚度小的方向设约束装置有利于顺利沉桩。

7.6.11 H型钢桩送桩时，锤的能量损失约 1/3\~4/5，故桩端持力层较好时，一般不送桩。

7.6.12 大块石或混凝土块容易嵌入 H 钢桩的槽口内，随桩一起沉入下层土内，如遇硬土层则使沉桩困难，甚至继续锤击导致桩体失稳，故应事先清障。

## 8 承台施工

## 8.1 基坑开挖

8.1.3 目前大型基坑越来越多，且许多工程位于建筑群中或闹市区。完善的基坑开挖方案，对确保邻近建筑物和公用设施（煤气管线、上下水道、电缆等）的安全至关重要。本条中所列的各项工作均应慎重研究以定出最佳方案。

8.1.4 外降水可降低主动土压力，增加边坡的稳定；内降水可增加被动土压，减少支护结构的变形，且利于机具在基坑内作业。

8.1.5 软土地区基坑开挖分层均衡进行极其重要。某电厂厂房基础，桩断面尺寸为 450mm ×450mm，基坑开挖深度 4.5m。由于没有分层挖土，由基坑的一边挖至另一边，先挖部分的桩体发生很大水平位移，有些桩由于位移过大而断裂。类似的由于基坑开挖失当而引起的事故在软土地区屡见不鲜。因此对挖土顺序必须合理适当，严格均衡开挖，高差不应超过 1m；不得于坑边弃土；对已成桩须妥善保护，不得让挖土设备撞击；对支护结构和已成桩应进行严密监测。

## 8.2钢筋和混凝土施工

8.2.2 大体积承台日益增多,钢厂、电厂、大型桥墩的承台一次浇注混凝土量近万方，厚达3\~4m。对这种桩基承台的浇注,事先应作充分研究。当浇注设备适应时，可用平铺法；如不适应，则应从一端开始采用滚浇法，以减少混凝土的浇注面。对水泥用量，减少温差措施均需慎重研究；措施得当，可实现一次浇注。

## 9 桩基工程质量检查及验收

9.1.1\~9.1.3 现行国家标准《建筑地基基础工程施工质量验收规范》（GB 50202）和行业标准《建筑基桩检测技术规范》（JGJ 106）以强制性条文规定必须对基桩承载力和桩身完整性进行检验。桩身质量与基桩承载力密切相关，桩身质量有时会严重影响基桩承载力，桩身质量检测抽样率较高，费用较低，通过检测可减少桩基安全隐患，并可为判定基桩承载力提供参考。

9.2.1\~9.4.5 对于具体的检测项目，应根据检测目的、内容和要求，结合各检测方法的适用范围和检测能力，考虑工程重要性、设计要求、地质条件、施工因素等情况选择检测方法和检测数量。影响桩基承载力和桩身质量的因素存在于桩基施工的全过程中，仅有施工后的试验和施工后的验收是不全面、不完整的。桩基施工过程中出现的局部地质条件与勘察报告不符、工程桩施工参数与施工前的试验参数不同、原材料发生变化、设计变更、施工单位变更等情况，都可能产生质量隐患，因此，加强施工过程中的检验是有必要的。不同阶段的检验要求可参照现行《建筑地基基础工程施工质量验收规范》（GB 50202）和现行《建筑基桩检测技术规范》（JGJ 106）执行。

<table><tr><td>中国建筑标准设计研究院</td><td>刘敏</td><td></td><td></td></tr><tr><td>天津市新型建材建筑设计研究院 现代设计集团华东建筑设计研究院有限公司李来宝 宋青君 吴江斌</td><td>马训</td><td></td><td></td></tr><tr><td>中冶集团建筑研究总院</td><td></td><td>张玉玲 钟东波</td><td></td></tr><tr><td>中国建筑科学研究院</td><td></td><td></td><td>朱春明 郝猷猷 杨生贵 宫剑飞 张东刚</td></tr><tr><td>上海岩土工程勘察设计研究院</td><td>杨石飞</td><td></td><td></td></tr><tr><td>机械工业勘察设计研究院</td><td></td><td>张苏民 张玉守 戚长军</td><td></td></tr><tr><td>中国京冶建设工程承包公司</td><td>付文光</td><td></td><td></td></tr><tr><td>济南市建筑设计研究院</td><td></td><td>高传印 徐承强</td><td></td></tr><tr><td>天津大学建筑设计研究院</td><td>安海玉</td><td></td><td></td></tr><tr><td>天津市房屋鉴定勘测设计院</td><td>邓永胜</td><td></td><td></td></tr><tr><td>天津市岩土工程勘察院</td><td>李连营</td><td></td><td></td></tr><tr><td>山东建筑工程学院设计研究院</td><td>王同果</td><td></td><td></td></tr><tr><td>山东建筑工程学院土木系</td><td>王示</td><td></td><td></td></tr><tr><td>山东省建筑设计研究院</td><td>张维汇</td><td></td><td></td></tr><tr><td>肇庆市建筑工程质量检测站</td><td></td><td></td><td></td></tr></table>

## 附加说明 为本规范提供资料的单位及个人名单