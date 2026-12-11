<template lang="">



<h2 >Publication Summary</h2>
<ul>
	<li>
		<b>Journal Papers</b>: &emsp;IEEE Transactions on Software Engineering(TSE) * 5, &emsp; ACM Transactions on Software Engineering and Methodology(TOSEM) * 6,  &emsp;
		Empirical Software Engineering(EMSE) * 1, &emsp;
		Journal of Systems and Software(JSS) *3.&emsp; Information and Software Technology(IST) * 2, &emsp; Journal of Software: Evolution and Process(JSEP) * 2; &emsp; Journal of Computer Science and Technology(JCST) * 1; &emsp;Automated Software Engineering Journal(ASEJ) * 1.
	</li>
	<li>
	<b>Conference Papers</b>: &emsp;FSE * 6, &emsp;ASE * 6, &emsp;ISSTA * 2,&emsp;ICSE * 3,&emsp;ACL * 1, &emsp;SANER * 1,&emsp;ISSRE * 2,&emsp;ICPC * 2,&emsp;MSR * 2,&emsp;COMPSAC * 1,&emsp; Internetware * 1,&emsp;SEKE * 1,&emsp;APSEC * 4.
	</li>
	<li>
		<b>Papers in Chinese</b>: &emsp;软件学报 * 3, &emsp;计算机科学 * 1,&emsp; 计算机工程与应用 * 1,&emsp; 高等工程教育研究 * 1.
	</li>
</ul>







	<h2 id="publications">Publications</h2>
        <!-- &#35; Co-First Author,&emsp;* Corresponding Author;&emsp;C: Conference Paper,&emsp;J: Journal Paper. -->
	<template v-for="pub in publications">
		<h2>
			<b>{{pub.year}}</b>
		</h2>
		<p style="text-align:justify" v-for="item in pub.items">
		<span v-if="item.id.length > 0">[{{item.id}}]</span>&nbsp;
		<strong>{{item.short}}.</strong>&emsp;
			<a v-if="item.doi.length>0" :href="item.doi">{{item.title}}</a>
			<span v-else>{{item.title}}</span>.&emsp;
			<i v-if="item.CCF_grade.length > 0">{{ item.CCF_grade }}</i>
			<!-- //这里写你想添加的badge,pub.CCF_grade是字符串,具体的等级 -->
			&nbsp;&nbsp;
			<i v-if="item.award_winning"><font color="#A92217"><b>[{{item.award_winning_title}}]</b></font> 
			<img src="../assets/award.png" style="max-width:2.5%;min-width:2.5%; border-radius: 50%"/>
			</i>
			<!-- //这里写你想添加的badge,award_winning是布尔型,所以只决定badge的有无即可 -->
			<br>
			<span v-for="(auth,index) in item.authors">
			
			<template v-if="auth == 'Ni Chao' || auth == 'Chao Ni' || auth == '倪超'">
				<b>
					<u>
					{{auth}}
					</u>
				</b>
			</template>
			<template v-else>
				{{auth}}
			</template>
			<template v-if="item.corresponding_authors.indexOf(auth) != -1">*</template>
			<template v-if="index != item.authors.length-1">, </template>
			<template v-else>.</template>
			</span>
			<small>
					Accepted in <i>{{item.long}}</i>, {{pub.year}}.
					&nbsp;<a :href="item.pdf" :download="`item.title`.pdf">[pdf]</a>
					&nbsp;<a v-if="item.doi.length>0" :href="item.doi">[doi]</a>
			</small>
		</p>
	</template>
</template>
<script>
import confs from '../global/index'
export default {
	data() {
		return {
			publications: [
			{	year: "2026",
				items: [
					{
							id: "C31",
							short: "APSEC",
							long: confs["APSEC"],
							title: "Code-Aware Prediction of GitHub Issue Resolution Difficulty via Localized Heterogeneous Graph Learning",
							authors: ["Xinchen Zhong", "Xin Yin", "Xinrui Li", "Chao Ni"],
 							corresponding_authors: ["Chao Ni"],
							pdf: ".",
							doi: "",
							CCF_grade: "(CCF-C)",
							award_winning: true,
							award_winning_title: "Distinguished Paper Award"
						},
					{
							id: "J21",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Breaking Waiting: Accelerating Android GUI Testing via Widget Readiness Analysis",
							authors: ["Xinrui Li", "Xin Yin", "Chao Ni", "Xiaohua Xin", "Carolyn Sun", "Jue Wang", "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/tosem26-breakwaiting.pdf",
							doi: "https://doi.org/10.1145/3844728",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C30",
							short: "ASE",
							long: confs["ASE"],
							title: "AEG-Edit: Bridging API Evolution and Code Semantics for Accurate API Usage in Code Generation",
							authors: ["Yitong Lin", "Haoye Tian", "Dehai Zhao", "Chao Ni", "Xiaohu Yang", "Xiaoxue Ren"],
 							corresponding_authors: [""],
							pdf: "./pdf/ase26-p2449.pdf",
							doi: "https://doi.org/10.1145/3832783.3834415",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "J20",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Hunk-Constrained DPO: Segment-Level Optimization for Secure and Correct LLM Code Generation",
							authors: ["Qianshuo Huang", "Xin Yin", "Xinrui Li", "Chao Ni"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/tosem26-dpo.pdf",
							doi: "https://doi.org/10.1145/3816250",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C29",
							short: "ACL",
							long: confs["ACL_F"],
							title: "RepoDistill: Distilling Repository Knowledge through Compression-Aware Budget Allocation and Policy Optimization",
							authors: ["Xin Yin", "Zixiang Ding", "Yiang Zhang", "Qiang Wang", "Rui Wang", "Chao Ni", "Zhe Cui"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/2026.findings-acl.217.pdf",
							doi: "https://doi.org/10.18653/v1/2026.findings-acl.217",
							CCF_grade: "(CCF-A)",
							award_winning: false
						}
					,
						{
							id: "C28",
							short: "FSE",
							long: confs["FSE"],
							title: "Aligning with Human Coding Preferences for Improving Code Generation",
							authors: ["Xin Yin", "Chao Ni", "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/fse26-p194.pdf",
							doi: "https://doi.org/10.1145/3808113",
							CCF_grade: "(CCF-A)",
							award_winning: false
						}
					,
					
						{
							id: "C27",
							short: "FSE",
							long: confs["FSE"],
							title: "Adaptive Mutation Scheduling with Deep Reinforcement Learning for Smart Contract Fuzzing",
							authors: ["Qianqian Pang", "Xin Yin", "Tingting Bi","Lingfeng Bao", "Chao Ni", "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/fse26-p273.pdf",
							doi: "https://doi.org/10.1145/3808121",
							CCF_grade: "(CCF-A)",
							award_winning: false
						}
					]
			},

			{		year: "2025",
					items: [
					
							{
							id: "J19",
							short: "JSS",
							long: confs["JSS"],
							title: "Improving the Ability of Pre-trained Language Model by Imparting Large Language Model's Experience.",
							authors: ["Xin Yin", "Chao Ni",  "Xinrui Li", "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/jss.2025.112744.pdf",
							doi: "https://doi.org/10.1016/j.jss.2025.112744",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
						{
							id: "C26",
							short: "ICSE",
							long: confs["ICSE_D"],
							title: "JUnitGenie: A Framework for Path-Sensitive Unit Test Generation with Large Language Models",
							authors: ["Dianshu Liao", "Xin Yin", "Shidong Pan", "Chao Ni", "Zhenchang Xing", "Xiaoyu Sun"],
							corresponding_authors: [""],
							pdf: "./pdf/icse26-demos-p10.pdf",
							doi: "https://doi.org/10.1145/3774748.3787600",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
							{
							id: "C25",
							short: "ASE",
							long: confs["ASE"],
							title: "Enhancing LLM's Ability to Generate More Repository-Aware Unit Tests Through Precise Context Injection",
							authors: ["Xin Yin", "Chao Ni", "Xinrui Li", "Liushan Chen", "Guojun Ma", "Xiaohu Yang"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/ase25-p342.pdf",
							doi: "https://doi.org/10.1109/ASE63991.2025.00058",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
							{
							id: "C24",
							short: "ASE",
							long: confs["ASE"],
							title: "Navigating the Labyrinth: Path-Sensitive Unit Test Generation with Large Language Models",
							authors: ["Dianshu Liao", "Xin Yin", "Shidong Pan", "Chao Ni", "Zhenchang Xing", "Xiaoyu Sun"],
							corresponding_authors: [""],
							pdf: "./pdf/ase25-p410.pdf",
							doi: "https://doi.org/10.1109/ASE63991.2025.00063",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C23",
							short: "ASE",
							long: confs["ASE"],
							title: "PrefGen: A Preference-Driven Methodology for Secure Yet Gas-Efficient Smart Contract Generation",
							authors: ["Zhiyuan Peng", "Xin Yin", "Zijie Zhou", "Chenhao Ying", "Chao Ni", "Yuan Luo"],
							corresponding_authors: [""],
							pdf: "./pdf/ase25-p220.pdf",
							doi: "https://doi.org/10.1109/ASE63991.2025.00034",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C22",
							short: "APSEC",
							long: confs["APSEC"],
							title: "Reliable Code Generation with Test Case Prioritization and Cognitive Validation",
							authors: ["Lingyun Huang", "Xin Yin", "Xinrui Li", "Chao Ni"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/apsec25-p35.pdf",
							doi: "https://doi.org/10.1109/APSEC66846.2025.00021",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
						
							{
								id: "C21",
							short: "APSEC",
							long: confs["APSEC"],
							title: "Enhancing Commit Classification for Software Maintenance with Adversarial Learning",
							authors: ["Xinrui Li", "Xin Yin", "Chao Ni"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/apsec25-p33.pdf",
							doi: "https://doi.org/10.1109/APSEC66846.2025.00020",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
							{
							id: "J18",
							short: "EMSE",
							long: confs["EMSE"],
							title: "Learning-based Models for Vulnerability Detection: An Extensive Study",
							authors: ["Chao Ni", "Xin Yin", "Liyu Shen", "Shaohua Wang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/EMSE-D-25-00073.pdf",
							doi: "https://doi.org/10.1007/s10664-025-10734-x",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
										{
							id: "J17",
							short: "TSE",
							long: confs["TSE"],
							title: "Enhancing Project-Specific Code Completion by Inferring Internal API Information",
							authors: ["Le Deng", "Xiaoxue Ren", "Chao Ni", "Ming Liang", "David Lo", "Zhongxin Liu"],
 							corresponding_authors: [""],
							pdf: "./pdf/TSE-2024-10-0572.pdf",
							doi: "https://doi.org/10.1109/TSE.2025.3592823",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "C20",
							short: "ISSRE",
							long: confs["ISSRE"],
							title: "A Cascaded Pipeline for Self-Directed, Model-Agnostic Unit Test Generation via LLMs",
							authors: ["Chao Ni","Xiaoya Wang","Xin Yin", "Liushan Chen","Guojun Ma"],
							corresponding_authors: [""],
							pdf: "./pdf/issre25-p172.pdf",
							doi: "https://doi.org/10.1109/ISSRE66568.2025.00037",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					{
							id: "J16",
							short: "ASEJ",
							long: confs["ASEJ"],
							title: "Semi-Supervised Software Vulnerability Assessment via Code Lexical and Structural Information Fusion",
							authors: ["Xiang Chen", "Wenlong Pei", "Yiling Huang", "Guilong Lu", "Yong Liu", "Chao Ni"],
 							corresponding_authors: [""],
							pdf: "./pdf/asej25.pdf",
							doi: "https://doi.org/10.1007/s10515-025-00526-4",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					{
							id: "J15",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Abundant Modalities Offer More Nutrients: Multi-Modal-Based Function-level Vulnerability Detection",
							authors: ["Chao Ni", "Xin Yin", "Xinrui Li", "Xiaodan Xu", "Zhi Yu"],
 							corresponding_authors: [""],
							pdf: "./pdf/TOSEM-2024-0521.pdf",
							doi: "https://doi.org/10.1145/3731557",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "C19",
							short: "ISSTA",
							long: confs["ISSTA"],
							title: "More Effective JavaScript Breaking Change Detection via Dynamic Object Relation Graph",
							authors: ["Dezhen Kong","Jiakun Liu","Chao Ni", "David Lo","Lingfeng Bao"],
							corresponding_authors: [""],
							pdf: "./pdf/issta25-p1525.pdf",
							doi: "https://doi.org/10.1145/3728980",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "C18",
							short: "ICPC",
							long: confs["ICPC"],
							title: "Sembug: Detecting Logic Bugs in DBMS through Generating Semantic-aware Non-Optimizing Query",
							authors: ["Shiyang Ye", "Chao Ni", "Jue Wang", "Qianqian Pang", "Xinrui Li", "Xiaodan Xu"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/icpc25-p34.pdf",
							doi: "https://doi.org/10.1109/ICPC66645.2025.00021",
							CCF_grade: "(CCF-B)",
							award_winning: false
						}
					]
				},
				{
					year: "2024",
					items: [
					{
							id: "C17",
							short: "ICSE",
							long: confs["ICSE"],
							title: "What You See Is What You Get: Attention-based Self-guided Automatic Unit Test Generation",
							authors: ["Xin Yin", "Chao Ni", "Xiaodan Xu", "Xiaohu Yang"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/ICSE55347.2025.00105.pdf",
							doi: "https://doi.org/10.1109/ICSE55347.2025.00105",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "J14",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Distinguishing LLM-generated from Human-written Code by Contrastive Learning",
							authors: ["Xiaodan Xu", "Chao Ni", "Xinrong Guo", "Shaoxuan Liu", "Xiaoya Wang", "Kui Liu", "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/TOSEM-2023-0376.pdf",
							doi: "https://doi.org/10.1145/3705300",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "J13",
							short: "TSE",
							long: confs["TSE"],
							title: "Enhancing Bug-Inducing Commit Identification: A Fine-Grained Semantic Analysis Approach",
							authors: ["Lingxiao Tang", "Chao Ni", "Qiao Huang", "Lingfeng Bao"],
 							corresponding_authors: [""],
							pdf: "./pdf/TSE-2024-04-0176.pdf",
							doi: "https://doi.org/10.1109/TSE.2024.3468296",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					{
							id: "C16",
							short: "APSEC",
							long: confs["APSEC"],
							title: "Automatic Commit Range Identification of Untagged Version",
							authors: ["Yan Zhu", "Lingfeng Bao", "Chengjie Chen", "Lexiao Zhang", "Xin Yin","Chao Ni"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/apsec24-p128.pdf",
							doi: "https://doi.org/10.1109/APSEC65559.2024.00018",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
					{
							id: "J12",
							short: "TSE",
							long: confs["TSE"],
							title: "Multitask-based Evaluation of Open-Source LLM on Software Vulnerability",
							authors: ["Xin Yin", "Chao Ni", "Shaohua Wang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/TSE-2024-01-0041.pdf",
							doi: "https://doi.org/10.1109/TSE.2024.3470333",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C15",
							short: "ISSTA",
							long: confs["ISSTA"],
							title: "ThinkRepair: Self-Directed Automated Program Repair",
							authors: ["Xin Yin", "Chao Ni", "Shaohua Wang","Zhenhao Li", "Limin Zeng", "Xiaohu Yang"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/issta24main-p840.pdf",
							doi: "https://doi.org/10.1145/3650212.3680359",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C14",
							short: "FSE",
							long: confs["FSE"],
							title: "Natural Is The Best: Model-Agnostic Code Simplification for Pre-trained Large Language Models",
							authors: ["Yan Wang", "Xiaoning Li", "Tien Nguyen", "Shaohua Wang","Chao Ni", "Ling Ding"],
							corresponding_authors: [""],
							pdf: "./pdf/fse24main-p437.pdf",
							doi: "https://doi.org/10.1145/3643753",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C13",
							short: "MSR",
							long: confs["MSR"],
							title: "MegaVul: A C/C++ Vulnerability Dataset with Comprehensive  Code Representation",
							authors: ["Chao Ni", "Liyu Shen", "Xiaohu Yang", "Yan Zhu","Shaohua Wang"],
							corresponding_authors: ["Yan Zhu"],
							pdf: "./pdf/msr2024-data-tool-p88.pdf",
							doi: "https://doi.org/10.1145/3643991.3644886",
							CCF_grade: "(CCF-C)",
							award_winning: false
						}
					]
				},
				{
					year: "2023",
					items: [
						{
							id: "J11",
							short: "TSE",
							long: confs["TSE"],
							title: "Federated Learning for Software Engineering: A Case Study of Code Clone Detection and Defect Prediction",
							authors: ["Yanming Yang", "Xing Hu", "Zhipeng Gao", "Jinfu Chen", "Chao Ni", "Xin Xia", "David Lo"],
 							corresponding_authors: [""],
							pdf: "./pdf/tse-2022-12-0515.pdf",
							doi: "https://doi.org/10.1109/TSE.2023.3347898",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},

						{
							id: "J10",
							short: "JSS",
							long: confs["JSS"],
							title: "Boosting Multi-objective Just-in-time Software Defect Prediction by Fusing Expert Metrics and Semantic Metrics",
							authors: ["Xiang Chen", "Hongling Xia", "Wenlong Pei",  "Chao Ni", "Ke Liu"],
 							corresponding_authors: ["Xiang Chen"],
							pdf: "./pdf/JSS-111853.pdf",
							doi: "https://doi.org/10.1016/j.jss.2023.111853",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
						{
							id: "C12",
							short: "ASE",
							long: confs["ASE_I"],
							title: "Unifying Defect Prediction, Categorization, and Repair by Multi-task Deep Learning",
							authors: ["Chao Ni", "Kaiwen Yang", "Yan Zhu", "Xiang Chen", "Xiaohu Yang"],
 							corresponding_authors: ["Yan Zhu"],
							pdf: "./pdf/ase23-industry-challenge-54.pdf",
							doi: "https://doi.org/10.1109/ASE56229.2023.00083",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C11",
							short: "ASE",
							long: confs["ASE_I"],
							title: "Function-level Vulnerability Detection Through Fusing Multi-Modal Knowledge",
							authors: ["Chao Ni", "Xinrong Guo", "Yan Zhu", "Xiaodan Xu", "Xiaohu Yang"],
 							corresponding_authors: ["Yan Zhu"],
							pdf: "./pdf/ase23-industry-challenge-25.pdf",
							doi: "https://doi.org/10.1109/ASE56229.2023.00084",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},

						{
							id: "C10",
							short: "FSE",
							long: confs["FSE_I"],
							title: "C3: Code Clone-based Identification of Duplicated Components",
							authors: ["Yanming Yang", "Ying Zou", "Xing Hu", "David Lo", "Chao Ni", "John Grundy", "Xin Xia"],
 							corresponding_authors: ["Xing Hu"],
							pdf: "./pdf/fse23industry-p64.pdf",
							doi: "https://doi.org/10.1145/3611643.3613883",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C9",
							short: "Internetware",
							long: confs["Internetware"],
							title: "An Empirical Study of the Apache Voting Process on Open Source Community Governance",
							authors: ["Jisheng Wang", "Lingfeng Bao", "Chao Ni"],
 							corresponding_authors: ["Lingfeng Bao"],
							pdf: "./pdf/internetware23.pdf",
							doi: "https://doi.org/10.1145/3609437.3609454",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
						{
							id: "C8",
							short: "FSE",
							long: confs["FSE"],
							title: "Distinguishing Look-Alike Innocent and Vulnerable Code by Subtle Semantic Representation Learning and Explanation",
							authors: ["Chao Ni", "Xin Yin", "Kaiwen Yang", "Dehai Zhao", "Zhenchang Xing", "Xin Xia"],
 							corresponding_authors: ["Xin Xia"],
							pdf: "./pdf/fse23main-p1405.pdf",
							doi: "https://doi.org/10.1145/3611643.3616358",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C7",
							short: "MSR",
							long: confs["MSR"],
							title: "Boosting Just-in-Time Defect Prediction with Specific Features of C/C++ Programming Languages in Code Changes",
							authors: ["Chao Ni", "Xiaodan Xu", "Kaiwen Yang", "David Lo"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/msr23-technical91.pdf",
							doi: "https://doi.org/10.1109/MSR59073.2023.00072",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
						{
							id: "C6",
							short: "ICPC",
							long: confs["ICPC"],
							title: "FVA: Assessing Function-Level Vulnerability by Integrating Flow-Sensitive Structure and Code Statement Semantic",
							authors: ["Chao Ni", "Liyu Shen", "Wei Wang", "Xiang Chen", "Xin Yin", "Lexiao Zhang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/icpc23-p34.pdf",
							doi: "https://doi.org/10.1109/ICPC58990.2023.00048",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					]
				},
				{
					year: "2022",
					items: [
					{
							id: "J9",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Code-line-level bugginess identification: How far have we come, and how far have we yet to go?",
							authors: ["Zhaoqiang Guo", "Shiran Liu", "Xutong Liu",  "Wei Lai", "Mingliang Ma", "Xu Zhang", "Chao Ni", "Yibiao Yang",  "Yanhui Li", "Lin Chen", "Guoqiang Zhou", "Yuming Zhou"],
 							corresponding_authors: ["Yuming Zhou"],
							pdf: "./pdf/tosem-2022-codeline.pdf",
							doi: "https://doi.org/10.1145/3582572",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "C5",
							short: "SANER",
							long: confs["SANER"],
							title: "Automatic Identification of Crash-inducing Smart Contracts",
							authors: ["Chao Ni", "Cong Tian", "Kaiwen Yang", "David Lo", "Jiachi Chen",  "Xiaohu Yang"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/saner23-p1836.pdf",
							doi: "https://doi.org/10.1109/SANER56733.2023.00020",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					
						{
							id: "C4",
							short: "ISSRE",
							long: confs["ISSRE"],
							title: "Detecting and Defending CSRF at API-Level",
							authors: ["Shun Wang", "Chao Ni", "Jianbo Wang",  "Changhai Nie"],
 							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/issre22-p3938.pdf",
							doi: "https://doi.org/10.1109/ISSREW55968.2022.00043",
							CCF_grade: "(CCF-B) - Industry Track",
							award_winning: false
						},
						{
							id: "C3",
							short: "FSE",
							long: confs["FSE"],
							title: "The Best of Both Worlds: Integrating Semantic Features with Expert Features for Defect Prediction and Localization",
							authors: ["Chao Ni", "Wei Wang", "Kaiwen Yang", "Xin Xia", "Kui Liu",  "David Lo"],
 							corresponding_authors: ["Xin Xia"],
							pdf: "./pdf/fse22main-p1305.pdf",
							doi: "https://doi.org/10.1145/3540250.3549165",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					]
				},
				{
					year: "2021",
					items: [
						{
							id: "J8",
							short: "TOSEM",
							long: confs["TOSEM"],
							title: "Just-In-Time Defect Prediction on JavaScript Projects: A Replication Study",
							authors: ["Chao Ni", "Xin Xia", "David Lo", "Xiaohu Yang", "Ahmed E. Hassan"],
 							corresponding_authors: ["Xin Xia"],
							pdf: "./pdf/tosem-2020-0133.pdf",
							doi: "https://doi.org/10.1145/3508479",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "J7",
							short: "IST",
							long: confs["IST"],
							title: "Revisiting Heterogeneous Defect Prediction: How Far Are We?",
							authors: ["Xiang Chen", "Yanzhou Mu", "Ke Liu", "Zhanqi Cui", "Chao Ni"],
							corresponding_authors: ["Xiang Chen"],
							pdf: "./pdf/chen2020.pdf",
							doi: "https://doi.org/10.1016/j.infsof.2020.106441",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					]
				},
				{
					year: "2020",
					items: [
						{
							id: "J6",
							short: "TSE",
							long: confs["TSE"],
							title: "Revisiting Supervised and Unsupervised Methods for Effort-Aware Cross-Project Defect Prediction",
							authors: ["Chao Ni", "Xin Xia", "David Lo", "Xiang Chen", "Qing Gu"],
							corresponding_authors: ["Qing Gu"],
							pdf: "./pdf/ni2020easc.pdf",
							doi: "https://doi.org/10.1109/TSE.2020.3001739",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
					]
				},
				{
					year: "2019",
					items: [
						{
							id: "J5",
							short: "JSEP",
							long: confs["JSEP"],
							title: "Do different cross-project defect prediction methods identify the same defective modules?",
							authors: ["Xiang Chen", "Yanzhou Mu", "Yubin Qu", "Chao Ni", "Meng Liu", "Tong He", "Shangqing Liu"],
							corresponding_authors: ["Xiang Chen"],
							pdf: "./pdf/chen2019smr.2234.pdf",
							doi: "https://doi.org/10.1002/smr.2234",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
						{
							id: "C2",
							short: "SEKE",
							long: confs["SEKE"],
							title: "Multi-project Regression based Approach for Software Defect Number Prediction",
							authors: ["Qiguo Huang", "Chao Ni", "Xiang Chen", "Qing Gu", "Kaibo Cao"],
							corresponding_authors: ["Chao Ni", "Qing Gu"],
							pdf: "./pdf/huang2019sdnp.pdf",
							doi: "https://doi.org/10.18293/SEKE2019-019",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
						{
							id: "J4",
							short: "JSEP",
							long: confs["JSEP"],
							title: "Multi-task Defect Prediction",
							authors: ["Chao Ni", "Xiang Chen", "Xin Xia", "Qing Gu", "Yingquan Zhao"],
							corresponding_authors: ["Qing Gu"],
							pdf: "./pdf/ni2019mask.pdf",
							doi: "https://doi.org/10.1002/smr.2203",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
						{
							id: "J3",
							short: "JSS",
							long: confs["JSS"],
							title: "An empirical study on pareto based multi-objective feature selection for software defect prediction",
							authors: ["Chao Ni", "Xiang Chen", "Fangfang Wu", "Yuxiang Shen", "Qing Gu"],
							corresponding_authors: ["Qing Gu"],
							pdf: "./pdf/ni2019mofes.pdf",
							doi: "https://doi.org/10.1016/j.jss.2019.03.012",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},						
					]
				},
				{
					year: "2018",
					items: [
						{
							id: "J2",
							short: "IST",
							long: confs["IST"],
							title: "Software Defect Number Prediction: Unsupervised v.s. Supervised Methods",
							authors: ["Xiang Chen", "Dun Zhang", "Yingquan Zhao", "Zhanqi Cui", "Chao Ni"],
							corresponding_authors: ["Xiang Chen"],
							pdf: "./pdf/chen2018sdnp.pdf",
							doi: "https://doi.org/10.1016/j.infsof.2018.10.003",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},
					]
				},
				{
					year: "2017",
					items: [
						{
							id: "J1",
							short: "JCST",
							long: confs["JCST"],
							title: "A Cluster Based Feature Selection Method for Cross-Project Software Defect Prediction",
							authors: ["Chao Ni", "Wangshu Liu", "Xiang Chen", "Qing Gu", "Daoxu Chen", "Qiguo Huang"],
							corresponding_authors: ["Qing Gu"],
							pdf: "./pdf/ni2017cluster.pdf",
							doi: "https://doi.org/10.1007/s11390-017-1785-0",
							CCF_grade: "(CCF-B)",
							award_winning: false
						},						 
						{
							id: "C1",
							short: "COMPSAC",
							long: confs["COMPSAC"],
							title: "FeSCH: A Feature Selection Method using Clusters of Hybrid-data for Cross-Project Defect Prediction",
							authors: ["Chao Ni", "Wangshu Liu", "Qing Gu", "Xiang Chen", "Daoxu Chen"],
							corresponding_authors: ["Qing Gu"],
							pdf: "./pdf/ni2017fesch.pdf",
							doi: "https://doi.org/10.1109/COMPSAC.2017.127",
							CCF_grade: "(CCF-C)",
							award_winning: false
						},
					]
				},
				{
					year: "中文/教育论文",
					items: [	
						{
							id: "CJ7",
							short: "CEISEE-2023",
							long: "China-Europe International Symposium on Software Engineering Education",
							title: "A New Talent Cultivation Model Under Open-Source Environment: A Case Study at Zhejiang University",
							authors: ["Chao Ni", "Jianwei Yin","Li Chen"],
							corresponding_authors: ["Chao Ni"],
							pdf: "./pdf/*.pdf",
							doi: "",
							CCF_grade: "(教育)",
							award_winning: true,
							award_winning_title:"Best Paper Award"
						},			
						{
							id: "CJ6",
							short: "高等工程教育研究-2022",
							long: "高等工程教育研究",
							title: "开源模式下我国软件人才培养的挑战和对策",
							authors: ["陈丽", "赵斌","倪超", "杨小虎"],
							corresponding_authors: ["陈丽"],
							pdf: "./pdf/开源模式下我国软件人才培养的挑战和对策.pdf",
							doi: "https://doi.org/10.13328/j.cnki.jos.005836",
							CCF_grade: "(教育)",
							award_winning: false
						},			
						
						{
							id: "CJ5",
							short: "软件学报-2020",
							long: "软件学报",
							title: "一种基于卷积神经网络的砂岩显微图像特征表示方法",
							authors: ["李娜", "顾庆","姜枫", "郝慧珍", "于华", "倪超"],
							corresponding_authors: ["顾庆"],
							pdf: "./pdf/一种基于卷积神经网络的砂岩显微图像特征表示方法.pdf",
							doi: "https://doi.org/10.13328/j.cnki.jos.005836",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "CJ4",
							short: "软件学报-2019",
							long: "软件学报",
							title: "基于特征迁移和实例迁移的跨项目缺陷预测方法",
							authors: ["倪超", "陈翔", "刘望舒", "顾庆", "黄启国", "李娜"],
							corresponding_authors: ["顾庆"],
							pdf: "./pdf/基于特征迁移和实例迁移的跨项目缺陷预测方法.pdf",
							doi: "https://doi.org/10.13328/j.cnki.jos.005712",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						{
							id: "CJ3",
							short: "计算机工程与应用-2019",
							long: "计算机工程与应用",
							title: "FSDNP：针对软件缺陷数预测的特征选择方法",
							authors: ["李叶飞", "官国飞", "葛崇慧", "陈翔", "倪超", "钱柱中"],
							corresponding_authors: ["倪超"],
							pdf: "./pdf/FSDNP：针对软件缺陷数预测的特征选择方法.pdf",
							doi: "https://doi.org/10.3778/j.issn.1002-8331.1811-0103",
							CCF_grade: "(CCF-C， 中文核心)",
							award_winning: false
						},
						{
							id: "CJ2",
							short: "计算机学报-2018",
							long: "计算机学报",
							title: "跨项目软件缺陷预测方法研究综述",
							authors: ["陈翔","王莉萍", "顾庆","王赞", "倪超", "刘望舒", "王秋萍"],
							corresponding_authors: ["陈翔"],
							pdf: "./pdf/跨项目软件缺陷预测方法研究综述.pdf",
							doi: "https://doi.org/10.11897/SP.J.1016.2018.00254",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},
						
						{
							id: "CJ1",
							short: "软件学报-2016",
							long: "软件学报",
							title: "静态软件缺陷预测方法研究",
							authors: ["陈翔", "顾庆", "刘望舒", "刘树龙", "倪超"],
							corresponding_authors: ["陈翔"],
							pdf: "./pdf/静态软件缺陷预测方法研究.pdf",
							doi: "https://doi.org/10.13328/j.cnki.jos.004923",
							CCF_grade: "(CCF-A)",
							award_winning: false
						},				
					]
				},

			]
		}
	}
}
</script>
<style lang="">
	
</style>