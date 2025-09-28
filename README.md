# HES SQL
We present HES-SQL, a novel hybrid training framework that advances Text-to-SQL generation through the integration of thinking-mode-fused supervised fine-tuning (SFT) with Group Relative Policy Optimization (GRPO). Our approach introduces three key innovations: (1) a skeleton-completeness scoring mechanism that enhances preference alignment between generated queries and optimal SQL structures, (2) a query-latency-aware reward system that incentivizes the generation of computationally efficient SQL queries, and (3) a self-distillation process for thinking-mode completion that prevents degradation of the model's reasoning capabilities. This framework enables hybrid thinking models to switch between reasoning and non-reasoning modes while improving SQL query accuracy and execution efficiency. 
	
Experimental evaluation, conducted on MySQL 8.0 and SQLite 3.42 under controlled single-user conditions, demonstrates that HES-SQL achieves competitive performance with execution accuracies of 79.14\% and 54.9\% on the BIRD and KaggleDBQA benchmarks, respectively. Query latency is measured as the end-to-end execution time of generated queries on the DBMS, averaged over multiple runs to mitigate variance. Efficiency gains range from 11\% to 20\% relative to supervised baselines. Our results establish a new paradigm for Text-to-SQL systems that effectively balances semantic accuracy with computational efficiency through execution-informed reinforcement learning. The proposed methodology has significant implications for developing robust natural language interfaces to databases and can be extended to broader structured generation tasks requiring both correctness and efficiency optimization.

## Installation Guide

This release is a preview and unofficial version. The dependencies are listed in the table below. Installation steps can be found in(./docs/install_guide.md)

<table>
  <tr>
    <th>Dependency</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>Ascend NPU Driver</td>
    <td rowspan="2">Under Development</td>
  <tr>
    <td>Ascend NPU Firmware</td>
  </tr>
  <tr>
    <td>Toolkit (Development Kit)</td>
      <td rowspan="3">Under Development</td>
  </tr>
  <tr>
    <td>Kernel (Operator Package)</td>
  </tr>
  <tr>
    <td>NNAL (Ascend Transformer Boost Acceleration Library)</td>
  </tr>
  <tr>
  </tr>
  <tr>
    <td>Python</td>
    <td><a href="https://gitee.com/ascend/pytorch#pytorch%E4%B8%8Epython%E7%89%88%E6%9C%AC%E9%85%8D%E5%A5%97%E8%A1%A8">Compatible PT Versions</a></td>
  </tr>
  <tr>
    <td>PyTorch</td>
    <td>2.5</td>
  </tr>
  <tr>
    <td>torch_npuplugin</td>
    <td rowspan="2">Under Development</td>
  </tr>
  <tr>
    <td>apex</td>
  </tr>
</table>


## User Guide

### Training Algorithms

<table>
  <thead>
    <tr>
      <th>Training Algorithm</th>
      <th>Guide</th>
      <th>Supported Models</th>
      <th>Release Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td  rowspan="3"> GRPO</td>
      <td><a href="docs/algorithms/grpo.md">Doc</a></td>
      <td  rowspan="1">
        <a href="docs/solutions/r1_zero_qwen25_7b.md">Qwen2.5-7B</a> <br>
        <a href="docs/solutions/r1_zero_qwen25_32b.md">Qwen2.5-32B</a> <br>
      </td>
      <td> Released</td>
    </tr>
    </tr>
    <tr>
      <td><a href="https://gitee.com/ascend/MindSpeed-MM/tree/master/examples/rl">Doc</a></td>
      <td  rowspan="1">
        <a href="https://gitee.com/ascend/MindSpeed-MM/tree/master/examples/rl">Qwen2.5VL-3B</a> <br>
        <a href="https://gitee.com/ascend/MindSpeed-MM/tree/master/examples/rl">Qwen2.5VL-7B</a> <br>
        <a href="https://gitee.com/ascend/MindSpeed-MM/tree/master/examples/rl">Qwen2.5VL-32B</a> <br>
      </td>
      <td> Released</td>
    </tr>
    <tr>
      <td><a href="docs/algorithms/grpo.md">Doc</a></td>
      <td  rowspan="1">
        <a href="examples/grpo/grpo_trainer_qwen3_8b.sh">Qwen3-8B</a> <br>
        <a href="examples/grpo/grpo_trainer_qwen3_235b_a22b.sh">Qwen3-235B-A22B</a> <br>
        <a href="docs/solutions/r1_zero_deepseek_671b.md"> DeepSeek-R1-671B </a> <br>
      </td>
      <td> Preview</td>
    <tr>
      <td> DAPO</td>
      <td><a href="docs/algorithms/dapo.md">Doc</a></td>
      <td  rowspan="1">
        <a href="examples/dapo/dapo_trainer_qwen25_32b.sh">Qwen2.5-32B</a> <br>
        <a href="examples/dapo/dapo_trainer_qwen3_30b_a3b.sh">Qwen3-30B-A3B</a> <br>
        <a href="examples/dapo/dapo_trainer_qwen3_32b.sh">Qwen3-32B</a> <br>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td> PPO</td>
      <td><a href="docs/algorithms/ppo.md">Doc</a></td>
      <td  rowspan="1">
        <a href="examples/ppo/ppo_trainer_qwen25_32b.sh">Qwen2.5-32B</a> <br>
      </td>
      <td> Preview</td>
    <tr>
      <td> DPO</td>
      <td><a href="docs/algorithms/dpo.md">Doc</a></td>
      <td  rowspan="1">
        <a href="examples/dpo/dpo_trainer_qwen3_30b_a3b.sh">Qwen3-30B-A3B</a> <br>
      </td>
      <td> Preview</td>
    </tr>
    </tr>
  </tbody>
</table>
Note: "Preview" indicates a preview, unofficial release; "Released" indicates an official release.

Note: For algorithms launched using Ray (such as GRPO), environment variables need to be configured in[runtime_env.yaml](./configs/envs/runtime_env.yaml).

### Core Features

<table>
  <thead>
    <tr>
      <th>Core Feature</th>
      <th>Guide</th>
      <th>Applicable Algorithms</th>
      <th>Release Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Integrated Worker</td>
      <td><a href="docs/features/integrated_worker.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
      </td>
      </td>
      <td> Released</td>
    </tr>
    <tr>
      <td>Data Module Design</td>
      <td><a href="docs/features/data_module_design.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Resharding</td>
      <td><a href="docs/features/resharding.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Remove Padding</td>
      <td><a href="docs/features/remove_padding.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Context Parallel</td>
      <td><a href="docs/features/context_parallel.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
        DPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Partial Rollout</td>
      <td><a href="docs/features/partial_rollout.md">Doc</a></td>
      <td  rowspan="1">
        GRPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
  </tbody>

</table>


### Efficiency Tools

<table>
  <thead>
    <tr>
      <th>Tool Feature</th>
      <th>Guide</th>
      <th>Applicable Algorithms</th>
      <th>Release Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Training Monitor</td>
      <td>  <a href="docs/features/logging_wandb_tensorboard.md">Doc</a> </td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
        DPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Performance Optimization</td>
      <td>  <a href="docs/features/profiler.md">Doc</a> </td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
        DPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Accuracy Analysis</td>
      <td>  <a href="docs/features/msprobe.md">Doc</a> </td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
    <tr>
      <td>Deterministic Computation</td>
      <td>  <a href="docs/features/deterministic_computation.md">Doc</a> </td>
      <td  rowspan="1">
        GRPO <br>
        DAPO <br>
        PPO <br>
        DPO <br>
      </td>
      </td>
      <td> Preview</td>
    </tr>
  </tbody>
</table>
Note: "Preview" indicates a preview, unofficial release; "Released" indicates an official release.


## Acknowledgments

MindSpeed RL is jointly contributed by the following Huawei departments and Ascend ecosystem partners:

Huawei:

  - Computing Product Line

  - 2012 Lab

  - Public Development Department

  - Global Technical Service Department

  - Huawei Cloud
We also thank every community contributor for their PRs, working together to build a leading RL training and inference system.


## Disclaimer

### To MindSpeed RL Users
1. The models provided by MindSpeed RL are for non-commercial purposes only.

2. MindSpeed RL only suggests datasets that may be used for training; Huawei does not provide any datasets. If you use such datasets, ensure compliance with their respective licenses. Huawei is not liable for any infringement issues.

3. If you encounter any issues (functional or compliance-related), please submit an issue on Gitee.

4. MindSpeed RL depends on third-party open-source projects such as Megatron. Fixes for related issues depend on contributions from the respective communities. Huawei does not guarantee bug fixes or testing for all third-party software.

### To Dataset Owners
If you do not want your dataset mentioned in MindSpeed RL models, or wish to update descriptions, please submit an issue on Gitee. We will promptly update or remove the dataset description as requested.
