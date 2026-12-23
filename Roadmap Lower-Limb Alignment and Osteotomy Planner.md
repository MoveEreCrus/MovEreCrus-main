# Roadmap: Lower-Limb Alignment and Osteotomy Planner

A 12-week portfolio project at about 8–10 hours a week, assuming you know basic Python.

## What you will build

A tool that takes a leg CT scan, separates the bones, measures leg alignment and simulates a high tibial osteotomy (cutting and tilting the shin bone to shift load in the knee). It also creates simulated X-rays from the CT.

This is a research and learning project, not a tool for real patient decisions.

## Roadmap at a glance

| Weeks | Stage | You are done when |
| --- | --- | --- |
| 1–2 | Learn the basics | You can explain the alignment angles |
| 3 | Get and view data | A leg CT is open in 3D |
| 4–5 | Segment the bones | Femur and tibia masks are scored |
| 6–7 | Measure alignment | Angles are calculated by code |
| 8–9 | Simulate the surgery | You can see before and after |
| 10 | Add X-rays | A simulated front-view X-ray is produced |
| 11–12 | Publish | Code, demo and report are online |

## Weeks 1–2: Learn the basics

- Anatomy: femur, tibia, fibula, patella, and the hip, knee and ankle joint centres.
- Alignment: the mechanical axis, hip-knee-ankle (HKA) angle, mLDFA (femur joint-line angle) and MPTA (tibia joint-line angle).
- Imaging: DICOM and NIfTI files, voxel spacing, Hounsfield units.
- Tools: 3D Slicer, then Python with SimpleITK, NumPy and PyVista.

## Week 3: Get and view data

- Start with [BoneHub/vsd-lower-extremities-seg](https://huggingface.co/datasets/BoneHub/vsd-lower-extremities-seg), a ready-made set of 30 lower-body CT scans with bone labels and 3D meshes (~9.21 GB total).
- Read the license before using or showing any data, and cite the source.
- Open a few cases in 3D Slicer and check that hip, knee and ankle are all in the scan.

## Weeks 4–5: Segment the bones

1. Try simple thresholding first, and note where it fails (usually at touching joints).
2. Run TotalSegmentator. Its tibia, fibula and patella task needs a [separate license, free for non-commercial use](https://www.salnus.com/datasets/totalsegmentator).
3. Compare both with the provided masks using the Dice score and surface distance.
4. Optional: train your own nnU-Net if you have a GPU. Keep some subjects aside for testing only.

## Weeks 6–7: Measure alignment

1. Mark the hip centre (fit a sphere to the femoral head), knee centre and ankle centre. Do it by hand first, then automate.
2. Define a front-view plane and calculate HKA, mLDFA and MPTA.
3. Compare your automatic points and angles with the ones from the dataset landmarks or your own manual marks. Report the error in mm and degrees.

A CT is taken lying down, so its alignment can differ from a standing X-ray. Say this in your report.

## Weeks 8–9: Simulate the surgery

1. Read how a medial opening-wedge high tibial osteotomy is planned.
2. Define a cut plane and a hinge point on the tibia mesh.
3. Rotate the lower fragment until the weight-bearing line crosses the knee at your chosen target. About 62% of tibial width from the inner side is a classic reference.
4. Show the wedge angle, the gap and the alignment before and after.

Stretch goal for arthroplasty (joint replacement): draw the femur and tibia resection planes for a total knee replacement, perpendicular to the mechanical axes.

## Week 10: Add X-rays

- Make simulated X-rays (digitally reconstructed radiographs) from your CT with DiffDRR.
- Project your 3D landmarks onto them and measure the same angles in 2D.
- Optional: train a small landmark detector on these images. State that it was tested only on simulated X-rays.

## Weeks 11–12: Publish

- A GitHub repository with a clear README, setup steps and screenshots. Do not upload data you are not allowed to share.
- A simple demo (Streamlit or a 3D Slicer module) and a 2-minute video.
- A 2–4 page report: problem, method, results, limitations.


> **Lower-limb alignment and osteotomy planning tool** (personal project) Built a Python pipeline for bone segmentation and alignment measurement from CT, tested on \[N\] subjects (Dice \[x\], HKA error \[y\]°), with a high tibial osteotomy simulation.

## If you are short on time

Do weeks 1–7 only, using the provided masks. Accurate, well-tested alignment measurement is a solid project on its own.
