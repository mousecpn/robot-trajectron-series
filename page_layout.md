- Page layout
    - Home
    - Models
        - RT
        - RT-V2
        - RT-V3
    - Publications
    - About

- Home
    - Robot Trajectron: Probabilistic Shared Control framework
        - A series of probabilistic frameworks for shared-control robotics — from tabletop grasping to navigation and full SE(3) grasping — combining trajectory prediction, imitation learning, and Bayesian inference to assist users with diverse abilities.
    
    - Mission
    
        This research aims to address a critical gap in assistive robotics: how can users with physical disabilities—who rely on noisy, low-bandwidth interfaces such as chin joysticks or neural implants—effectively control high-DoF robotic systems?

        The Robot Trajectron series develops probabilistic shared-control frameworks that infer user intent from motion history and contextual cues, providing intelligent assistance that reduces cognitive and physical workload without removing user agency.

        Applications span robotic wheelchairs, assistive manipulators, brain-computer interface (BCI) controlled robots, and general teleoperation for subsea maintenance, surgery, and industrial tasks.

    - Model Principles
    
        - Robot Trajectron series realize shared control through posterior estimation of a probabilistic model, as:
            - $p(i|u,c) \propto p(u|i) p(i|c)$
            - where $i$ is the user intent, $u$ is the user command, and $c$ is the context (e.g. environment state, task goal).
    
    - Task generalization
        - 3D tabletop grasping
        - 2D navigation
        - SE(3) grasping
    
    - Interface Generalization
        - Keyboard control
        - Joystick control
        - Brain-machine interfaces (BMI)
    
    
    - Evoluation: From tabletop grasping -> 2D navigation -> SE(3) grasping
        - 2024 ICRA Robot Trajectron
            - First work in the series. Dynamics-aware trajectory prediction in 3D translational space. Shared control via Artificial Potential Fields. Outperforms MaxEnt IOC in intent estimation and handling intent changes.
        - 2025 Journal (Under review) Robot Trajectron V2
            - Extends to 2D navigation. Adds contextual occupancy map encoding, Imagined Rollout RL to address causal confusion, sampling-based safe control, and Bayesian posterior inference over user commands. Validated with BMI on non-human primates.
        - 2026 In Preparation Robot Trajectron V3
            - Extends to full SE(3) robotic grasping. Transformer-based encoding of point clouds and candidate grasp poses. Factorized translational and rotation-conditioned distributions. Asynchronous shared control mechanism to reduce cognitive load.


- Robot Trajectron: Trajectory Prediction-based Shared Control for Robot Manipulation
    
    - Abstract
        - We address the problem of (a) predicting the trajectory of an arm reaching motion based on a few seconds of the motion's onset, and (b) leveraging this predictor to facilitate shared-control manipulation tasks, easing the cognitive load of the operator by assisting them in their anticipated direction of motion. Our novel intent estimator, the Robot Trajectron (RT), produces a probabilistic representation of the robot's anticipated trajectory based on its recent position, velocity, and acceleration history. Taking arm dynamics into account allows RT to capture the operator's intent better than other state-of-the-art models that only use the arm's position, making it particularly well-suited to assist in tasks where the operator's intent is susceptible to change.

    - Contributions
        - Dynamics-aware Intent Estimation
            - Unlike prior methods that use only arm positions, RT incorporates position, velocity, and acceleration, enabling early and robust intent inference even for noisy trajectories.
        - Table-plane Target Mapping
            - Predicted 3D velocity GMMs are projected onto the table plane, producing a 2D probability map over potential grasp targets. The most likely goal updates continuously.

        - Agreement-based Shared Control
            - Combines Goal Attraction Field (GAF) and Trajectory Following Field (TFF) via an agreement mechanism that gives the user full override ability when their intent conflicts with the AI.

    - Architecture
        - RT follows a Conditional Variational Autoencoder (CVAE) architecture. The past encoder processes position, velocity, and acceleration history via LSTM. A latent variable r captures the multi-modal nature of future trajectories. The decoder generates Gaussian Mixture Model (GMM) parameters for future velocities at each timestep.
        - [I will insert a figure here showing the architecture of RT, with the past encoder, latent variable, and future decoder.]
    
      - Demonstration
        - [I will insert a video here showing RT in action, with the user controlling the robot arm and RT assisting in reaching the target.]





- Robot Trajectron V2: A Probabilistic Shared Control Framework for Navigation

    - Abstract
        - We propose a probabilistic shared-control solution for navigation, called Robot Trajectron V2 (RT-V2), that enables accurate intent prediction and safe, effective assistance in human–robot interaction. RT-V2 jointly models a user's long-term behavioral patterns and their noisy, low-dimensional control signals by combining a prior intent model with a posterior update that accounts for real-time user input and environmental context. The prior captures the multimodal and history-dependent nature of user intent using recurrent neural networks and conditional variational autoencoders, while the posterior integrates this with uncertain user commands to infer desired actions. Validated across human keyboard experiments and brain-machine interface experiments with non-human primates.

    - Challenges
        - Shared control must resolve two competing tensions that existing methods fail to fully address:
            - ⚖️ Action-Noise Dilemma
                - The controller must execute the user's intended actions while filtering interface noise. But noise and genuine intent changes look the same from the outside. Over-filtering suppresses intent; under-filtering fails to assist.

            - 🔀 Disagreement Dilemma
                - Linearly blending a safe user command with a safe controller command can produce an unsafe result. When navigating around an obstacle, the blend of "go left" and "go right" may collide with the obstacle.
        - [I will insert a figure here illustrating these two dilemmas, showing how noise and intent changes can look similar, and how blending commands can lead to unsafe outcomes.]

    - Architecture
        - Imitation Learning Prior
            - A twin policy trained on successful trajectories via CVAE-LSTM captures the non-Markovian, multi-modal nature of human navigation intent. Encodes both dynamics (position, velocity, acceleration) and context (occupancy map with goals and obstacles).
        - Imagined Rollout RL
            - To address causal confusion in imitation learning, RT-V2 simulates future interactions using an approximate dynamics model and receives reward signals (+1 for goal, −1 for collision) via an Actor-Critic framework with maximum entropy regularization.
        - Bayesian Posterior Inference
            - At each timestep, the current user command (noisy input) is incorporated via Bayes' rule. The posterior blends prior intent prediction with a Gaussian likelihood model for the user interface's noise characteristics.
        - Sampling-based Safe Control
            - Inspired by MPPI, RT-V2 samples action trajectories from the posterior and iteratively refines them using importance weighting, selecting the collision-free action sequence that maximizes the safety likelihood.
        - [I will insert a figure here showing the architecture of RT-V2, with the prior intent model and the posterior update mechanism.]
    
    - Demonstrations
        - Navigation in Simulation
            - [8 videos, 2 rows, 4 columns, showing different scenarios of navigation with obstacles and goals.]
        - Visualization of Trajectory Prediction
            - [8 videos, 2 rows, 4 columns, showing the predicted trajectories and how they evolve over time with user input.]
        - Shared Control with Brain-Machine Interface 
            - [4 videos, 2 rows, 2 columns, each video is with a text captions.]

- Robot Trajectron V3: A Probabilistic Shared Control Framework for SE(3) Robotic Grasping
    - Abstract
        - We address the challenge of teleoperating robotic arms for high-DoF manipulation tasks. We propose Robot Trajectron V3 (RT-V3), a probabilistic shared control framework for SE(3) grasping. RT-V3 leverages a CVAE architecture with a transformer-based encoder to process point clouds and candidate grasp poses. The action distribution is factorized into a translational distribution and a rotation distribution conditioned on translation — explicitly modeling the user's tendency to prioritize position before orientation. Intent is inferred via Bayesian posterior estimation. Real-world studies show significant improvements in success rate, efficiency, and reduced physical and mental workload compared to baselines.

    - Framework
        - Transformer-based Encoding
            - A transformer encoder processes the point cloud of the scene and candidate grasp poses, capturing complex spatial relationships and enabling generalization to novel objects and configurations.
        - Factorized Action Distribution
            - The future action distribution is factorized into a translational distribution and a rotation distribution conditioned on translation, reflecting the natural human tendency to prioritize position before orientation in grasping tasks.
        - Bayesian Intent Inference
            - User commands are integrated via Bayesian posterior estimation, allowing RT-V3 to adapt its assistance based on real-time user input while maintaining a probabilistic representation of intent.
        - Asynchronous Shared Control
            - To reduce cognitive load, RT-V3 employs an asynchronous shared control mechanism where the user can choose when to receive assistance, allowing for more intuitive and flexible interaction.
        [I will insert a figure here showing the architecture of RT-V3, highlighting the transformer encoder, factorized action distribution, and asynchronous control mechanism.]

    - Demonstrations
        - Highlight Reel
            - [A video montage showing RT-V3 in action across various grasping scenarios, demonstrating its ability to assist users in complex manipulation tasks.]
        - Trajectory Prediction Visualization
            - [8 videos, 2 rows, 4 columns, showing the predicted trajectories for both translation and rotation, and how they evolve with user input.]
        - Real world grasping studies
            - [12 videos, 3 rows, 4 columns, each video with text captions describing the scenario and outcomes.]
        - Comparison with Baselines
            - [One video showing a side-by-side comparison of RT-V3 and a baseline method, highlighting differences in success rate, efficiency, and user workload.]
        - Failure Cases
            - [One video showing a failure case, with analysis of what went wrong and potential areas for improvement.]


- About
    - Team member
    - Institution




