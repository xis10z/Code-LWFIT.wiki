LWFIT was used for the analysis of the dataset:
* SM Shermer, C Jenkins, M Chandler, FC Langbein. **Magnetic resonance spectroscopy data for GABA quantification using MEGAPRESS pulse sequence**. Data set, IEEE Data Port, 15th August 2019. [[DOI:10.21227/ak1d-3s20]](http://dx.doi.org/10.21227/ak1d-3s20)

The results are in the matlab live scripts and PDF files below, using the templates from the code. The matlab live scripts without the results are also in the code to serve as example of how to use it in general.

**Dataset 1** was a series of MEGA_PRESS spectra obtained using the Siemens WIP MEGA-PRESS implementation for a liquid solution phantom containing fixed concentrations of Creatine and NAA with incrementally increased concentrations of GABA. The Matlab live script code and matching PDF file are
  * [Notebook_E1_with_results.mlx](uploads/516719feab8c9bc0af858484c05e8a33/Notebook_E1_with_results.mlx),
    [Notebook_E1_with_results.pdf](uploads/fdd2cc9e699a54a6d1e324465ca32612/Notebook_E1_with_results.pdf)

**Dataset 2** was a series of MEGA_PRESS spectra obtained using the Siemens WIP MEGA-PRESS implementation for a liquid solution phantom containing fixed concentrations of Creatine and NAA with incrementally increased concentrations of GABA as above but in this case no pH adjustment was made to deliberately miscalibrate the spectra. The Matlab live script code and matching PDF file are
  * [Notebook_E2_with_results.mlx](uploads/ff2de6c1d892ef3558ab57b6feb3b9e9/Notebook_E2_with_results.mlx),
    [Notebook_E2_with_results.pdf](uploads/ff9573b6162c8df8f704bc1f78427fa4/Notebook_E2_with_results.pdf)

**Dataset 3** consists of a series MEGA-PRESS spectra obtained using the Siemens WIP MEGA-PRESS sequence for a liquid solution phantom containing fixed concentrations of NAA, Creatine, Glutamine and Glutamate and varying concentrations of GABA. The Matlab live script code and matching PDF file are
  * [Notebook_E3_with_results.mlx](uploads/e5d468e104bc0609f88dcbb74770319b/Notebook_E3_with_results.mlx),
    [Notebook_E3_with_results.pdf](uploads/09ef60c4d4c0224d239e74a51b3b6510/Notebook_E3_with_results.pdf)

**Dataset 4** are spectra obtained for a series of gel phantoms with fixed concentrations of NAA, Creatine, Glutamine and Glutamate and varying concentrations of GABA.  MEGAPRESS spectra were acquired with two different acquisition bandwidths and repeated several days apart, resulting in 4 subseries (a,b,c,d).  The Matlab live script code and matching PDF file are
  * [Notebook_E4a_with_results.mlx](uploads/bed5ea12e6b2d4b4228d8e12077452ae/Notebook_E4a_with_results.mlx),
    [Notebook_E4a_with_results.pdf](uploads/f1e032dbace258486561d1810fc46c6b/Notebook_E4a_with_results.pdf)

  * [Notebook_E4b_with_results.mlx](uploads/07d6a5bb402ed78e4c4dc1af2e5bbf42/Notebook_E4b_with_results.mlx),
    [Notebook_E4b_with_results.pdf](uploads/865c9bcba7ebd18ba033e5914da20ed3/Notebook_E4b_with_results.pdf)

  * [Notebook_E4c_with_results.mlx](uploads/17dd51aa7f87b1d7717138a569dfb5b8/Notebook_E4c_with_results.mlx),
    [Notebook_E4c_with_results.pdf](uploads/ddb644419e6434354c4e8aef6fbcb071/Notebook_E4c_with_results.pdf)

  * [Notebook_E4d_with_results.mlx](uploads/2a3cf242e9180247bcd912fcda4775f2/Notebook_E4d_with_results.mlx),
    [Notebook_E4d_with_results.pdf](uploads/fdb70a76f2a65269f3ee4f62a12fdc53/Notebook_E4d_with_results.pdf)

Further details on the analysis are available in 
* CW Jenkins, M Chandler, FC Langbein, SM Shermer. **Benchmarking GABA Quantification: A Ground Truth Data Set and Comparative Analysis of TARQUIN, LCModel, jMRUI and Gannet.** [[arxiv:1909.02163]](https://arxiv.org/abs/1909.02163).