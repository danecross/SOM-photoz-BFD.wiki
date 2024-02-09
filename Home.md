Welcome to the SOM-photoz-BFD wiki! This wiki serves as full documentation for this pipeline. Each module listed below represents a step in the making of photometric redshift bins for galaxy surveys. The intended data flow is as follows:

<img src="https://github.com/danecross/SOM-photoz-BFD/blob/main/pipeline/data_flow.png" width="1000">

# Table of Contents

1. **`Data Preparation`**
- [How the Data Should be Formatted](https://github.com/danecross/SOM-photoz-BFD/wiki/Data-Preparation-%E2%80%90-How-the-Data-Should-be-Formatted)
2. **`SOM`**
- [Building Note: NoiseSOM](https://github.com/danecross/SOM-photoz-BFD/wiki/SOM-%E2%80%90-Building-Note)
- [Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/SOM-%E2%80%90-Tutorial)
- [Function Library](https://github.com/danecross/SOM-photoz-BFD/wiki/SOM-%E2%80%90-Function-Library)
3. **`XferFn`**
- Gaussian Transfer Function
    - [Gaussian Transfer Function Methodology](https://github.com/danecross/SOM-photoz-BFD/wiki/Gaussian-Transfer-Function-%E2%80%90-Methodology)
    - [Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/Gaussian-Transfer-Function-%E2%80%90-Tutorial)
    - [Function Library](https://github.com/danecross/SOM-photoz-BFD/wiki/Gaussian-Simulations-%E2%80%90-Function-Library)
- External Transfer Function
    - [External Transfer Function Methodology](https://github.com/danecross/SOM-photoz-BFD/wiki/External-Transfer-Function-%E2%80%90-Methodology)
    - [Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/External-Transfer-Function-%E2%80%90-Tutorial)
    - Function Library
4. **`PZC`**
- [Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Tutorial)
- [Function Library](https://github.com/danecross/SOM-photoz-BFD/wiki/PZC-%E2%80%90-Function-Library)
- Applying Weights 
5. **`TomographicBins`**
- [Methodology](https://github.com/danecross/SOM-photoz-BFD/wiki/TomographicBins-%E2%80%90-Methodology)
- [Tutorial](https://github.com/danecross/SOM-photoz-BFD/wiki/TomographicBins-%E2%80%90-Tutorial)
- [Function Library](https://github.com/danecross/SOM-photoz-BFD/wiki/TomographicBins-%E2%80%90-Function-Library)
6. **`pipeline_tools`**
- [Function Library](https://github.com/danecross/SOM-photoz-BFD/wiki/Pipeline-Tools-%E2%80%90-Function-Library)
7. Making the Pipeline
- Basic Pipeline
- Parallelization Notes