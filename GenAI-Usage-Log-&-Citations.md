_Owner: OSU Visualization Team | Last updated: 2026-02-15 | Status: Active_

# GenAI Usage Log & Citations

## Purpose
How AI was used, prompts/summaries, and attributions (matches course policy).

## Entry template
- **Date:** YYYY-MM-DD
- **Owner:** @name
  - **Purpose:** TBD
  - **Prompt/input (summary):** TBD
  - **Output (summary):** TBD
  - **Where applied:** TBD
  - **Verification:** TBD
  - **Attribution/citations:** TBD

## Entries

- **Date:** 2026-02-01
- **Owner:** Juan Guerrero
  - **Purpose:** Identify and resolve overlapping tasks in the team's sprint planning board.
  - **Prompt/input (summary):** "List all tasks from the 'Visualization Team Sprint Planning' project using gh. Identify overlaps based on title and description. Output a two-column table of links showing the primary task versus the overlapped task."
  - **Output (summary):** A recommendation list and a comparison table of redundant or overlapping tasks in the GitHub project.
  - **Where applied:** GitHub Project "Visualization Team Sprint Planning".
  - **Verification:** Manual audit of the suggested overlaps to confirm accuracy before closing redundant issues.
  - **Attribution/citations:** Gemini CLI (Google).

- **Date:** 2026-02-01
- **Owner:** Nicholas Vu
  - **Purpose:** Professionalizing and clarifying module documentation.
  - **Prompt/input (summary):** Provided initial draft of `CONFIGURATION_SERVICE_DETAILS.md` for revision.
  - **Output (summary):** A more professional, clear, and well-structured version of the technical documentation.
  - **Where applied:** `CONFIGURATION_SERVICE_DETAILS.md` (Configuration Service documentation).
  - **Verification:** Manual review of the revised text to ensure technical accuracy and alignment with project goals.
  - **Attribution/citations:** ChatGPT 5.2 (OpenAI).

- **Date:** 2026-03-03
- **Owner:** Juan Guerrero
  - **Purpose:** Improve Unit Tests to cover edge cases
  - **Prompt/input (summary):** Write pure Python tests for ROIStatistics, 
  - **Output (summary):** TBD
  - **Where applied:** TBD
  - **Verification:** TBD
  - **Attribution/citations:** TBD

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Create a MockHistogramRenderer for tests that returns a minimal valid PNG.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/MockHistogramRenderer.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/MockHistogramRenderer.py)

- **Date:** 2026-02-21
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Analyze the ClusterExtractor logic and implementations, derive suitable test cases to cover the most relevant scenarios
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_Cluster.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_Cluster.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write headless PyTest unit tests for ClusterAnalysisViewModel verifying properties and callbacks
are correctly forwarded to its parent RawDataViewModel.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ClusterAnalysisViewModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ClusterAnalysisViewModel.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Adapted from Claude Code:
Write headless PyTest unit tests for RawDataViewModel covering cluster selection state changes,
clearing results on ROI clearing, and cluster thumbnail configuration without Qt dependencies.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ClusteredEventSelection.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ClusteredEventSelection.py)

- **Date:** 2026-02-21
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Adapted from Claude Code:
Analyze the ClusterExtractor logic and implementations, derive suitable test cases to cover the
most relevant scenarios
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ClusterExtractorFactory.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ClusterExtractorFactory.py)

- **Date:** 2026-02-23
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** "Identify headless test cases for the clustered event widget to avoid Qt dependencies in CI."
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ClusterThumbnail.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ClusterThumbnail.py)

- **Date:** 2026-02-23
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** "Implement compute_cluster_sigmas utility and verify against known values"
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_compute_cluster_sigmas.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_compute_cluster_sigmas.py)

- **Date:** 2026-27-02
- **Owner:** Troy Rice
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** I need to create unit tests for this file under the tests directory, name it test_EventPersistenceService.
Ensure that all functions, edge cases, and paths are tested for storage and retrieval.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_EventPersistenceService.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_EventPersistenceService.py)

- **Date:** 2026-02-21
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Adapted from Claude Code:
Analyze the ClusterExtractor logic and implementations, derive suitable test cases to cover the
most relevant scenarios
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_GeneralClusterExtractor.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_GeneralClusterExtractor.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python tests for HistogramDataModel covering
from_pixel_data, bin_centers, bin_widths, and edge cases.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistogramDataModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistogramDataModel.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python unit tests for MatplotlibHistogramRenderer and MockHistogramRenderer verifying PNG generation.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistogramRenderer.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistogramRenderer.py)

- **Date:** 2026-02-26
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write comprehensive pure Python unit tests for HistoricalEventInspectorViewModel
covering formatting, physics conversion, and observer notifications.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistoricalEventInspectorViewModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistoricalEventInspectorViewModel.py)

- **Date:** 2026-03-02
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python unit tests for HistoricalFilterBarViewModel covering
initialization, setters, build_filter() keV/ADU conversion, apply/reset
callbacks, and classification_options.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistoricalFilterBarViewModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistoricalFilterBarViewModel.py)

- **Date:** 2026-02-26
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python unit tests for HistoricalViewModel event loading functionality and selection logic using a mock repository.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistoricalViewModel_events.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistoricalViewModel_events.py)

- **Date:** 2026-02-26
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python unit tests for HistoricalViewModel checking initialization,
state transitions, and configuration properties.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_HistoricalViewModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_HistoricalViewModel.py)

- **Date:** 2026-02-21
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Adapted from Claude Code:
Analyze the ClusterExtractor logic and implementations, derive suitable test cases to cover the
most relevant scenarios
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_LBNLClassicalClusterExtractor.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_LBNLClassicalClusterExtractor.py)

- **Date:** 2026-02-21
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Analyze the ClusterExtractor logic and implementations, derive suitable test cases to cover the most relevant scenarios
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_LBNLOptimizedClusterExtractor.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_LBNLOptimizedClusterExtractor.py)

- **Date:** 2026-02-26
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write unit tests for MockEventRepository ensuring returned mock data meets data type, energy, and clustering constraints.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_MockEventRepository.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_MockEventRepository.py)

- **Date:** 2026-02-26
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write unit tests for ParticleType enum and the classify_particle utility testing edge cases and classification thresholds.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ParticleType.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ParticleType.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Adapted from Claude Code:
Write headless PyTest unit tests for RawDataViewModel covering configuration, active tool changes,
and interaction with CCDCaptureModel without using Qt.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_RawDataViewModel.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_RawDataViewModel.py)

- **Date:** 2026-02-28
- **Owner:** Juan V. Guerrero
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write pure Python tests for ROIStatistics covering
from_roi_data, coordinate offsets, edge cases, and keV conversion.
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ROIStatistics.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ROIStatistics.py)

- **Date:** 2026-02-03
- **Owner:** Troy Rice
  - **Purpose:** Test edge cases we may have missed
  - **Prompt/input (summary):** Write unit tests for ZMQBasedEventRepository ensuring to cover all endpoints and edge cases
  - **Output (summary):** A series of unit tests with edge cases
  - **Where applied:** tests/test_ZMQBasedEventRepository.py
  - **Verification:** Manual traversal of generated unit test cases, often resulting in edits as we add more logic
  - **Attributions/citations:** Claude Code (inline citation in tests/test_ZMQBasedEventRepository.py)
