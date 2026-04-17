# Next-Generation ADCIRC‑ROM Model for Korean Coasts / 한국 연안용 차세대 ADCIRC‑ROM 모델 개발

## Overview / 개요

To build a *next‑generation* ADCIRC‑ROM model tailored for the Korean coast, we combine open bathymetric data (GEBCO 2025) and high‑resolution coastal soundings from Korea Hydrographic and Oceanographic Agency (KHOA), generate an adaptive unstructured mesh, perform high‑fidelity ADCIRC storm‑surge simulations, then train a two‑stage surrogate model that predicts maximum water levels given storm parameters.  The process described below is based on the internal process guide for constructing a surrogate model for Busan and its surroundings【756533568104492†L51-L115】【756533568104492†L126-L147】.  All steps are explained in English and Korean, with five example test scenarios at the end.

한국 연안에 특화된 **차세대 ADCIRC‑ROM** 모델을 개발하기 위해서는 GEBCO 2025 해저 지형 데이터와 해양수산부 국립해양조사원(KHOA)의 고해상도 수심 데이터를 결합하고, 비정규 삼각형 격자를 생성한 후, 고해상도 ADCIRC 폭풍해일 시뮬레이션을 수행하고, 폭풍 파라미터로부터 최대 해수면을 예측하는 2단계 서러깃(surrogate) 모델을 학습해야 한다. 아래 과정은 부산 항만용 서러깃 모델 구축 가이드【756533568104492†L51-L115】【756533568104492†L126-L147】를 바탕으로 작성되었다. 영어와 한국어를 함께 제공하며 마지막에 5개의 테스트 사례를 제시한다.

## 1. Data Acquisition and Pre‑processing / 데이터 수집 및 전처리

### 1.1 GEBCO bathymetry / GEBCO 수심 데이터

1. **Download GEBCO 2025 grid**: GEBCO provides a global 15‑arc‑second (≈500 m) resolution netCDF file with bathymetry on a regular grid.  The variables `lat` and `lon` are 1‑D arrays spaced by 15 arc‑seconds and `elevation` stores depth, where negative values correspond to sea floor【756533568104492†L20-L26】.  Use Python/xarray to load the data:

   ```python
   import xarray as xr
   ds = xr.open_dataset('GEBCO_2025.nc')
   depth = ds['elevation']  # negative values are depths
   lats, lons = ds['lat'], ds['lon']
   # Clip to Korean region (approx. 120–133°E, 32–40°N)
   sub = ds.sel(lat=slice(32, 40), lon=slice(120, 133))
   ```

2. **Understand vertical datum**: GEBCO uses the mean sea‑level (MSL) of a reanalysis base grid (SRTM15+ v2.7).  When combining with KHOA data (often referenced to Lowest Astronomical Tide or chart datum), convert to a common datum by adding or subtracting tidal offsets, as noted in the guide【756533568104492†L28-L33】.

3. **Inspect TID grid**: GEBCO includes a Type Identifier (TID) grid that indicates data source quality.  Codes such as 40 (indirect depth) and 70 (unknown quality) appear frequently around Korea; these areas should be replaced with KHOA soundings.  Codes like 20 (charted sounding) or 25 (hydrographic survey) can be retained【756533568104492†L34-L42】.

### 1.2 KHOA bathymetry / KHOA 수심 데이터

1. **Obtain high‑resolution soundings** (e.g., 10–25 m resolution) for specific Korean coastal regions from KHOA.  The data are often distributed as ASCII grids or GeoTIFF and referenced to chart datum.  Convert to the same vertical datum as GEBCO.

2. **Create a blending mask**: Based on the TID grid, generate a mask that selects cells with low‑quality TID codes (40, 70) and extends a buffer region (e.g., 3 – 5 km) inland/outland.  This mask will determine where KHOA data will replace GEBCO.  Use morphological dilation to smooth the mask and apply a feathering weight near the edges for a gradual transition【756533568104492†L89-L115】.

3. **Blend datasets**: For each masked location, interpolate the KHOA grid to the GEBCO resolution and compute a blended depth as

   \[\text{depth}_{\text{blend}} = w\,\text{depth}_{\text{KHOA}} + (1-w)\,\text{depth}_{\text{GEBCO}}\]

   where weight \(w\) varies from 1 in the mask interior to 0 outside.  Apply vertical datum adjustments before blending.  Save the blended grid as netCDF for later interpolation【756533568104492†L89-L115】.

KHOA 수심 데이터는 국내 연안의 세부 지형을 반영하는 고해상도 자료로, 차트 데이터 기준(LAT) 등 다른 기준면을 사용하므로 GEBCO와 같은 평균해수면 기준으로 변환해야 한다. 위의 TID 기반 마스크를 이용해 품질이 낮은 GEBCO 구역을 선정하고 부드럽게 블렌딩한다【756533568104492†L34-L42】【756533568104492†L89-L115】.

## 2. Adaptive Mesh Generation / 적응형 격자 생성

An unstructured triangular mesh captures complex coastal geometry and resolves shallow channels without excessive computational cost.

1. **Automatic shoreline extraction**: Use rasterio or GDAL to extract shoreline contours from the blended bathymetry; filter out small islands or lakes.  The guide demonstrates using `ocsmesh.raster` to identify land boundaries【756533568104492†L126-L147】.

2. **Define size function**: Choose a spatially varying element size: fine (≈100–200 m) near coastlines and ports, medium (≈500–1000 m) offshore, and coarse (>5 km) in the deep ocean.  A size function based on distance to coastline or bathymetric gradients can be built and stored as a raster.

3. **Generate mesh with JIGSAW**: Use OCSMesh to call the JIGSAW mesh generator: supply the shoreline polygons, region bounding box, and size function.  Interpolate the blended bathymetry onto the mesh and write ADCIRC’s `fort.14` file【756533568104492†L126-L147】.

4. **Quality checks**: Ensure minimum triangle angles (>20°), avoid slivers, and compute the Courant number under typical wave speeds; refine where necessary【756533568104492†L149-L154】.

한반도 연안의 복잡한 지형을 포착하기 위해 비정규 삼각형 격자를 생성한다. 해안선 추출, 공간적 요소 크기 지정, JIGSAW를 통한 격자 생성 및 품질 검사는 필수이다【756533568104492†L126-L147】.

## 3. High‑Fidelity ADCIRC Simulations / 고해상도 ADCIRC 시뮬레이션

1. **Prepare ADCIRC input files**: Besides the mesh (`fort.14`), prepare parameter file `fort.15` with tidal constituents and friction coefficients; `fort.22` for atmospheric forcing; `fort.63` to record time‑series outputs.  Use parameterizations for wind and pressure (e.g., Holland model) or external wind fields (OWI)【756533568104492†L164-L174】.

2. **Synthetic storm generation**: Build a dataset of storm scenarios by sampling central pressure drop, radius of maximum wind, forward speed, heading, and landfall location along Korean coasts.  The process guide provides Python pseudo‑code to sample these parameters from distributions【756533568104492†L164-L174】.  Include a range of historical typhoons and synthetic variants to cover west (Yellow Sea), south (East China Sea) and east (Sea of Japan) approaches.  Consider climate‑change scenarios with increased intensity.

3. **Run ADCIRC for each storm**: For each scenario, run ADCIRC for 5–7 days (including pre‑storm and post‑landfall periods) using HPC clusters.  Store maximum water level (max stage) and time of peak at each node, and optionally currents and wave setup.  Simulations may take ~8 hours per storm on hundreds of CPU cores; plan accordingly【756533568104492†L282-L293】.

4. **Validation**: Compare ADCIRC outputs with tide gauge observations for historical storms to calibrate bottom friction and wind fields.  Adjust parameters until hindcast error is within acceptable limits (e.g., RMS error < 0.3 m).

## 4. ROM Dataset Construction / ROM 데이터셋 생성

ADCIRC‑ROM uses a two‑stage surrogate: Stage 1 classifies each grid point as wet/dry and Stage 2 regresses the maximum water level.  Creating an effective dataset is critical.

1. **GridEncoder**: Use a uniform Cartesian grid covering the Korean domain (e.g., 256 × 256 cells) to encode spatial context.  For each ADCIRC node, compute its i‑j index on this grid, distance to nearest coastline, bathymetry, and boundaries.  Downsample the grid by a factor (e.g., 4) to reduce dimensionality while preserving patterns【756533568104492†L218-L247】.

2. **Input features**:
   - **Storm parameters**: central pressure drop \(\Delta p\), radius of maximum wind \(R_{\max}\), forward speed \(V\), heading \(\theta\), landfall coordinates (longitude, latitude).
   - **Tidal phase**: relative tide stage at landfall; compute using harmonic constituents (M2, K1) from `fort.15`.
   - **Bathymetry and distance**: local depth and distance to shoreline from GridEncoder.
   - **Other**: optional wave parameters (significant wave height), antecedent water level (spring/neap), or rainfall.

3. **Target variables**: For each grid point (or a subset), record the maximum water level (storm surge + tide) and a binary wet/dry indicator (threshold e.g., 0.3 m)【756533568104492†L194-L197】.  Normalize the target by subtracting mean sea level.

4. **Data splits**: Divide storms into training/validation/test sets (e.g., 70 / 20 / 10 %).  For realistic evaluation, ensure storms in the test set are distinct typhoons not used in training.

## 5. Training the Surrogate Model / 서러깃 모델 학습

1. **Stage 1 classifier**: Train a gradient‑boosted tree (XGBoost) or shallow neural network to predict wet/dry classification.  Use F1‑score or accuracy as the metric.  Adjust the classification threshold (default 0.3 m) to handle Korean tidal range【756533568104492†L748-L777】.

2. **Stage 2 regressor**: Train a regression model (e.g., multilayer perceptron or convolutional neural network) to predict maximum water level for wet points.  Use the GridEncoder features to provide spatial context.  Standardize inputs and outputs, and train using MSE loss.  The Busan guide suggested an R² > 0.80 for the XGBoost regressor and > 0.85 for neural networks【756533568104492†L282-L293】.

3. **Hyperparameter tuning**: Search over tree depth, number of trees, learning rate (for XGBoost), or number of hidden layers, activation functions (for ANN).  Implement cross‑validation on the training set.  Add regularization to prevent over‑fitting.

4. **Post‑processing**: For each prediction, combine Stage 1 and Stage 2 outputs: if classified dry, set water level to zero; otherwise, use the regressor’s prediction.  Add back the mean sea level and tide to produce total water level.

## 6. Evaluation and Next Steps / 평가 및 향후 계획

1. **Performance metrics**: Compute root‑mean‑square error (RMSE), mean absolute error (MAE), and coefficient of determination (R²) between ROM predictions and ADCIRC results.  Evaluate both on grid points and at gauge locations.  Assess classification precision/recall.

2. **Model robustness**: Test the surrogate on storms with tracks and intensities not seen during training.  Analyse errors near complex topography, small islands, and estuaries; refine the GridEncoder resolution or features accordingly.

3. **Enhancements**: Future work can incorporate wave coupling (ADCIRC + SWAN), rainfall‑runoff, and machine‑learning architectures such as CNN‑LSTM for temporal evolution【756533568104492†L282-L293】.

4. **Operational deployment**: Once validated, the surrogate can be used for rapid probabilistic hazard assessment.  For real‑time forecasts, input real storm forecasts (e.g., from Korea Meteorological Administration) and generate ensembles.

## 7. Example Test Scenarios / 테스트 사례 5가지

To illustrate how the next‑generation ADCIRC‑ROM could be tested, here are five example storm scenarios with different approaches around Korea.  These can be used to generate ADCIRC simulations and evaluate the surrogate.

| # | Scenario & description (English) | 시나리오 설명 (한국어) |
|---|--------------------------------|------------------|
| **1** | **Yellow Sea typhoon approaching west coast** – A synthetic typhoon approaches through the Yellow Sea and makes landfall near Gunsan.  Sample parameters: \(\Delta p=45 \mathrm{hPa}, R_{\max}=50\,\mathrm{km}, V=9\,\mathrm{m/s}, \theta=45°\) (northeast).  Evaluate surge amplification due to narrow shallow basin. | **서해안 접근 태풍** – 서해를 통해 군산 부근에 상륙하는 가상의 태풍. 중심기압차 45 hPa, 최대풍반경 50 km, 이동속도 9 m/s, 북동향 45°로 설정하여 서해의 만 조간대가 증폭 효과를 일으키는지 평가한다. |
| **2** | **Busan port hindcast (Typhoon Hinnamnor 2022)** – Use the actual track and wind/pressure data for Typhoon Hinnamnor.  Validate the model by comparing predicted surge at Busan and Ulsan gauge stations against observations.  Include wave effects if possible. | **부산항 재현 (힌남노 2022)** – 2022년 태풍 힌남노의 실측 경로와 풍압을 이용한 해일 재현. 부산·울산 조위관측소 자료와 비교하여 모델 정확도를 평가하고 파랑 효과를 포함한다. |
| **3** | **South coast oblique landfall** – A synthetic storm moves northwest from the East China Sea, landfall near Yeosu.  Parameters: \(\Delta p=60 \mathrm{hPa}, R_{\max}=40 \mathrm{km}, V=5 \mathrm{m/s}, \theta=340°\).  This tests surge in complex archipelago and strong tide–surge interaction. | **남해안 비스듬한 상륙** – 동중국해에서 북서로 이동하여 여수 부근에 상륙하는 가상 태풍. 중심기압차 60 hPa, 최대풍반경 40 km, 이동속도 5 m/s, 북북서향 340°로 설정하여 다도해의 복잡한 지형과 조석–해일 상호 작용을 평가한다. |
| **4** | **East Sea fast mover** – A small but fast typhoon traverses the Sea of Japan (East Sea) and grazes the east coast near Uljin.  Parameters: \(\Delta p=35 \mathrm{hPa}, R_{\max}=30 \mathrm{km}, V=15 \mathrm{m/s}, \theta=20°\).  Examine remote surge caused by wind setup and seiche in the East Sea. | **동해 빠른 태풍** – 동해를 횡단하며 울진 근해를 스치는 작은 규모의 고속 태풍. 중심기압차 35 hPa, 최대풍반경 30 km, 이동속도 15 m/s, 북북동향 20°로 설정하여 동해 내 진동(seiche)에 따른 원거리 해일을 분석한다. |
| **5** | **Climate‑change scenario** – Increase sea surface temperature and intensify the typhoon (\(\Delta p=80 \mathrm{hPa}, R_{\max}=70\,\mathrm{km}\)) approaching the west coast.  Include 0.5 m mean sea‑level rise.  This stresses the surrogate with conditions expected later in the century. | **기후변화 시나리오** – 서해안에 접근하는 태풍의 해수면온도 상승과 강도 증가(중심기압차 80 hPa, 최대풍반경 70 km) 및 평균 해수면 0.5 m 상승을 가정하여 21세기 말 예상되는 극한 상황에서 서러깃의 성능을 시험한다. |

## Conclusion / 결론

By systematically blending GEBCO and KHOA bathymetry, generating an adaptive triangular mesh, executing high‑fidelity ADCIRC simulations for a diverse suite of storms, and training a two‑stage surrogate model with appropriate spatial and physical features, one can produce a **next‑generation ADCIRC‑ROM** tailored to Korean coastal dynamics.  The process emphasises proper vertical datum handling, selective blending using TID codes【756533568104492†L34-L42】【756533568104492†L89-L115】, adaptive meshing【756533568104492†L126-L147】, and modern machine learning techniques for surrogate training【756533568104492†L194-L197】【756533568104492†L218-L247】.  Testing the model against both historical and synthetic scenarios—including climate‑change conditions—provides confidence that the surrogate can support rapid coastal hazard assessment and planning.

철저한 수심 자료 블렌딩, 적응형 격자 생성, 폭넓은 시나리오에 대한 고해상도 ADCIRC 시뮬레이션 수행, 그리고 2단계 머신러닝 서러깃 모델 학습을 통해 한국 연안 특성을 반영한 차세대 ADCIRC‑ROM을 구축할 수 있다. TID 코드 기반 선택적 블렌딩【756533568104492†L34-L42】【756533568104492†L89-L115】, 적응형 격자 기술【756533568104492†L126-L147】, 서러깃 훈련 시 공간적 맥락을 위한 GridEncoder 활용【756533568104492†L194-L197】【756533568104492†L218-L247】 등이 핵심이다. 역사적·가상·기후변화 시나리오를 모두 포함한 시험을 통해 모델 신뢰성을 확보하고, 빠른 해안 재해 평가 및 계획에 활용할 수 있다.
