# Installation (Lorien)

The following steps need to be done only once for the initial installation
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
export SCRAM_ARCH=el9_amd64_gcc12
cmsrel CMSSW_14_1_0
cd CMSSW_14_1_0/src
cmsenv
git clone -b v10.0.1-jhu-2d.1 --depth 1 https://gitlab.cern.ch/jhu-tools/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
git clone -b v4.0.0-jhu-2d.1 --depth 1 https://gitlab.cern.ch/jhu-tools/combineharvester.git CombineHarvester
sed -i 's/T minimum=1e-9/T minimum=0./g' HiggsAnalysis/CombinedLimit/interface/FastTemplate_Old.h
scram b -j 8
cd -
git clone -b v2.1  --depth 1 https://gitlab.cern.ch/jhu-tools/2DAlphabet.git
python3 -m venv twoD-env
source twoD-env/bin/activate
cd 2DAlphabet
python setup.py develop
cd -

git clone git@github.com:CMS-H3PO/HHH_2DAlphabet.git
cd HHH_2DAlphabet

mkdir -p logs
```
You now have all the required software installed and the enviroment set up.

To set up environment in a new shell, run the following
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
cd CMSSW_14_1_0
cmsenv
cd -
source twoD-env/bin/activate
cd HHH_2DAlphabet
```
or alternatively just source the activation script
```
cd HHH_2DAlphabet
source activate_env
```

# Running fits

First, define year for which you want to run the fits, e.g.
```
export YEAR=Run2
export RND_SEED=85147
```
Before running fits, ttbar histograms need to be rescaled in order to retain only the shape+acceptance effect of the theory systematic uncertainties that change both the shape and normalization given the fact that the ttbar process is normalized to a more precise theory calculation of the inclusive cross section and its uncertainty
```
cp -pv symlink2histograms_${YEAR}/TTbar_Histograms.root symlink2histograms_${YEAR}/TTbar_Histograms_inclNormSyst.root
python -u tools/rescaleTTbarSyst.py -i symlink2histograms_${YEAR}/TTbar_Histograms.root |& tee logs/rescaleTTbarSyst_${YEAR}_`date "+%Y%m%d_%H%M%S"`.log
```
## Validation region fits
For running fits and making plots for the boosted validation region, run
```
python -u runFit.py -y ${YEAR} -c boosted -r VR -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_boosted_VR_`date "+%Y%m%d_%H%M%S"`.log
```
To do the same for the semiboosted validation region, run
```
python -u runFit.py -y ${YEAR} -c semiboosted -r VR -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_semiboosted_VR_`date "+%Y%m%d_%H%M%S"`.log
```
To perform the same for the combination of boosted and semiboosted channels, run
```
python -u runFit.py -y ${YEAR} -c combined -r VR -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_combined_VR_`date "+%Y%m%d_%H%M%S"`.log
```
The 2DAlphabet statistical models are defined in `configs/*.json`. Some of the fit options and parameters might require some fine tuning for different years, channels, regions and polynomial orders. These are all defined in `configs/fit_configs.py`. Note that piping output to the `tee` command will both print it to the terminal and save it in a log file. The log file name will contain a timestamp.

Now set the best polynomial orders for `Run2`
```
export BEST_B=1
export BEST_SB=1
export BEST_CMB=1:1
```
To compute expected limits, we first need to generate toy data in the pass category of the signal regions. For this we use the pass-to-fail transfer functions (Rpf) obtained from the validation region fits. First, we need to extract the fit parameter values, which can be done using the following commands
```
echo -e "Boosted VR:\nOrder ${BEST_B} (best)" |& tee logs/printFitParameters_${YEAR}_VR_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_boosted_VR/${BEST_B}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_VR_`date "+%Y%m%d"`.log
echo -e "\n\nSemiboosted VR:\nOrder ${BEST_SB} (best)" |& tee -a logs/printFitParameters_${YEAR}_VR_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_semiboosted_VR/${BEST_SB}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_VR_`date "+%Y%m%d"`.log
```
The printed fit parameter values need to be put into `configs/rpfs.py` in order to plot the transfer functions
```
python -u tools/plotRpf.py -y ${YEAR} -r VR
```
The toy data is generated using the `tools/generateToys.py` script which imports the transfer functions from `configs/rpfs.py`
```
python -u tools/generateToys.py -y ${YEAR} -s ${RND_SEED} -t symlink2histograms_${YEAR}/TTbar_Histograms.root -d symlink2histograms_${YEAR}/JetHT_Histograms.root |& tee logs/generateToys_${YEAR}_`date "+%Y%m%d"`.log
```
Two output files are produced, `JetHT_Histograms_VR_pass_toy.root` with the toy data in the pass category of the validation regions and `JetHT_Histograms_SR_pass_toy.root` with the toy data in the pass category of the signal regions. These files need to be moved to the same folder with the other histogram files
```
mv -v JetHT_Histograms_*_pass_toy.root symlink2histograms_${YEAR}
```
<details>
<summary>Optional. Click to expand</summary>

## Validation region toy data fits
The toy data in the validation regions is used as a sort of sanity check that the toy data fits also converge
```
python -u runFit.py -y ${YEAR} -c boosted -r VR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_boosted_VR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
python -u runFit.py -y ${YEAR} -c semiboosted -r VR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_semiboosted_VR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
python -u runFit.py -y ${YEAR} -c combined -r VR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_combined_VR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
```
The Rpf parameter values can be printed with the following commands
```
echo -e "Boosted VR pass toy:\nOrder ${BEST_B} (best)" |& tee logs/printFitParameters_${YEAR}_VR_pass_toy_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_boosted_VR_pass_toy/${BEST_B}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_VR_pass_toy_`date "+%Y%m%d"`.log
echo -e "\n\nSemiboosted VR pass toy:\nOrder ${BEST_SB} (best)" |& tee -a logs/printFitParameters_${YEAR}_VR_pass_toy_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_semiboosted_VR_pass_toy/${BEST_SB}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_VR_pass_toy_`date "+%Y%m%d"`.log
```
The printed fit parameter values need to be put into `configs/rpfs.py` in order to plot the transfer functions
```
python -u tools/plotRpf.py -y ${YEAR} -r VR_pass_toy
```
Note that the best polynomial order for the toy data fits might in general be different from the real data fits.
</details>

## Signal region toy data fits
To perform the same checks for the signal region toy data for the benchmark signal mass point XToYHTo6B_MX-2500_MY-800 for the boosted channel, run
```
python -u runFit.py -y ${YEAR} -c boosted -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_boosted_SR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
```
To do the same for the semiboosted channel, run
```
python -u runFit.py -y ${YEAR} -c semiboosted -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_semiboosted_SR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
```
The Rpf parameter values can be printed with the following commands
```
echo -e "Boosted SR pass toy:\nOrder ${BEST_B} (best)" |& tee logs/printFitParameters_${YEAR}_SR_pass_toy_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_boosted_SR_pass_toy/${BEST_B}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_SR_pass_toy_`date "+%Y%m%d"`.log
echo -e "\n\nSemiboosted SR pass toy:\nOrder ${BEST_SB} (best)" |& tee -a logs/printFitParameters_${YEAR}_SR_pass_toy_`date "+%Y%m%d"`.log
python -u tools/printFitParameters.py -i ${YEAR}_semiboosted_SR_pass_toy/${BEST_SB}_area/fitDiagnosticsTest.root |& tee -a logs/printFitParameters_${YEAR}_SR_pass_toy_`date "+%Y%m%d"`.log
```
The printed fit parameter values need to be put into `configs/rpfs.py` in order to plot the transfer functions
```
python -u tools/plotRpf.py -y ${YEAR} -r SR_pass_toy
```
To perform the same calculations for the combination of boosted and semiboosted channels, run
```
python -u runFit.py -y ${YEAR} -c combined -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 |& tee logs/${YEAR}_combined_SR_pass_toy_`date "+%Y%m%d_%H%M%S"`.log
```

## Impacts and expected limits using Asimov dataset
To compute impacts and expected limits using an Asimov dataset for the benchmark signal mass point for the boosted channel, run
```
python -u runFit.py -y ${YEAR} -c boosted -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 -p ${BEST_B} --skipGoFTest --skipFTest --runImpacts --runLimits --Asimov |& tee logs/${YEAR}_boosted_SR_pass_toy_Asimov_impacts_limits_`date "+%Y%m%d_%H%M%S"`.log
```
To do the same for the semiboosted channel, run
```
python -u runFit.py -y ${YEAR} -c semiboosted -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 -p ${BEST_SB} --skipGoFTest --skipFTest --runImpacts --runLimits --Asimov |& tee logs/${YEAR}_semiboosted_SR_pass_toy_Asimov_impacts_limits_`date "+%Y%m%d_%H%M%S"`.log
```
To do the same for the combination of boosted and semiboosted channels, run
```
python -u runFit.py -y ${YEAR} -c combined -r SR_pass_toy -s XToYHTo6B_MX-2500_MY-800 -p ${BEST_CMB} --skipGoFTest --runImpacts --runLimits --Asimov |& tee logs/${YEAR}_combined_SR_pass_toy_Asimov_impacts_limits_`date "+%Y%m%d_%H%M%S"`.log
```
To compute expected limits using an Asimov dataset for multiple signal mass points for the boosted channel, run
```
python -u runFit.py -y ${YEAR} -c boosted -r SR_pass_toy --Asimov --multi --condor
```
To do the same for the semiboosted channel, run
```
python -u runFit.py -y ${YEAR} -c semiboosted -r SR_pass_toy --Asimov --multi --condor
```
Note that some mass points might require special processing with a modified `rMax` value for the limit computation to converge. These can be defined in `configs/fit_configs.py`. To compute expected limits for multiple signal mass points for the combination of boosted and semiboosted channels, run
```
python -u runFit.py -y ${YEAR} -c combined -r SR_pass_toy --Asimov --multi --condor
```
To obtain expected limits with no systematics enabled, i.e. nuisance parameters frozen, add the `--no-syst` switch.

Finally, to produce the expected limit plots, run
```
python -u tools/plotLimits.py -y ${YEAR} --minZ 0.1 --maxZ 200 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_2D_noSyst.png
python -u tools/plotLimits.py -y ${YEAR} --minZ 0.1 --maxZ 200 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_2D_withSyst.png

python -u tools/plotLimits.py -y ${YEAR} --minZ 0.7 --maxZ 1.3 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ -l old new -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratio_2D_new-old.png |& tee logs/${YEAR}_combined_expected_limit_ratio_2D_new-old_`date "+%Y%m%d_%H%M%S"`.log
python -u tools/plotLimits.py -y ${YEAR} --minZ 0.7 --maxZ 1.3 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratio_2D_withSyst-noSyst.png |& tee logs/${YEAR}_combined_expected_limit_ratio_2D_withSyst-noSyst_`date "+%Y%m%d_%H%M%S"`.log

python -u tools/plotLimits.py -y ${YEAR} --mX 1000 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-1000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 1200 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-1200.png
python -u tools/plotLimits.py -y ${YEAR} --mX 1600 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-1600.png
python -u tools/plotLimits.py -y ${YEAR} --mX 2000 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-2000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 2500 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-2500.png
python -u tools/plotLimits.py -y ${YEAR} --mX 3000 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-3000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 3500 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-3500.png
python -u tools/plotLimits.py -y ${YEAR} --mX 4000 --logY --minY 0.01 --maxY 1000 -i ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l noSyst old withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limits_1D_mX-4000.png

python -u tools/plotLimits.py -y ${YEAR} --mX 1000 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-1000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 1200 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-1200.png
python -u tools/plotLimits.py -y ${YEAR} --mX 1600 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-1600.png
python -u tools/plotLimits.py -y ${YEAR} --mX 2000 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-2000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 2500 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-2500.png
python -u tools/plotLimits.py -y ${YEAR} --mX 3000 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-3000.png
python -u tools/plotLimits.py -y ${YEAR} --mX 3500 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-3500.png
python -u tools/plotLimits.py -y ${YEAR} --mX 4000 --ratio --minY 0.7 --maxY 2.1 -i ./20260401/${YEAR}_combined_SR_pass_toy_multiSignal/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov_noSyst/ ./${YEAR}_combined_SR_pass_toy_multiSignal_Asimov/ -l old noSyst withSyst -f 1-b_1-sb_area -o ${YEAR}_combined_expected_limit_ratios_1D_mX-4000.png
```
