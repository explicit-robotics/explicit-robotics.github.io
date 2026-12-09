===================================
Getting Started (for Students)
===================================

.. contents:: Table of Contents
   :local:

*Exp[licit]* lets you simulate robots with the algorithms from the lecture: forward kinematics with the
Product of Exponentials formula, Jacobians, and the equations of motion
:math:`M(q)\ddot{q} + C(q,\dot{q})\dot{q} + G(q) = \tau`.
You can use it in **Python** or in **MATLAB**. Both versions have the same robots, the same functions and the
same examples, and they give the same results to machine precision.

Choose your language
====================

* **Python** (`Exp[licit]-py repository`_): free. It needs Python 3.9 or newer, NumPy and Matplotlib.
  It also runs in Google Colab without any installation.
* **MATLAB** (`Exp[licit]-MATLAB repository`_): needs MATLAB R2022a or newer. Symbolic derivations
  need the Symbolic Math Toolbox.

Option A: Python in the browser (no installation)
==================================================

Open the getting-started notebook in Google Colab and run the cells one after another:

.. raw:: html

   <p><a href="https://colab.research.google.com/github/explicit-robotics/Explicit-py/blob/main/notebooks/getting_started.ipynb" target="_blank">
   <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a></p>

Option B: Python on your computer
=================================

.. code-block:: bash

	git clone https://github.com/explicit-robotics/Explicit-py.git
	cd Explicit-py
	pip install -e ".[symbolic]"

	# test your installation: a window with a swinging double pendulum opens
	python examples/main_double_pendulum.py

We recommend a virtual environment (``python -m venv .venv``) or conda. If ``git`` is not installed, download the
repository as a ZIP file from GitHub and run ``pip install -e .`` inside the unzipped folder.

Option C: MATLAB
================

.. code-block::

	git clone https://github.com/explicit-robotics/Explicit-MATLAB.git

Open MATLAB, go to the *Exp[licit]-MATLAB* folder, and run ``setup`` in the Command Window.
Then run, for example, ``examples/main_doublePend.m``.

Your first simulation
=====================

Every simulation has the same structure:

1. compute the kinematic and dynamic quantities of the robot,
2. compute the control torque (this is where your controller goes),
3. integrate the equations of motion,
4. update the animation.

.. code-block:: python

	import numpy as np
	import explicit as ex

	robot = ex.DoublePendulum(m1=1, m2=1, l1=1, l2=1)
	robot.init()

	anim = ex.Animation(dimension=2, xlim=(-1.5, 1.5), ylim=(-2.5, 0.5))
	anim.init()
	anim.attach_robot(robot)

	q, dq, dt, t = np.deg2rad([50, 90]), np.zeros(2), 0.01, 0.0
	while t <= 5:
	    M = robot.get_mass_matrix(q)                    # (1) dynamics
	    C = robot.get_coriolis_matrix(q, dq)
	    G = robot.get_gravity_vector(q)
	    tau = np.zeros(robot.nq)                        # (2) your controller
	    ddq = np.linalg.solve(M, tau - C @ dq - G)
	    q, dq = ex.symplectic_euler(q, dq, ddq, dt)     # (3) integration
	    robot.update_kinematics(q)                      # (4) animation
	    anim.update(t)
	    t += dt

	anim.close()

The same program in MATLAB:

.. code-block:: MATLAB

	robot = DoublePendulum( 1, 1, 1, 1 );
	robot.init( );

	anim = Animation( 'Dimension', 2, 'xLim', [-1.5,1.5], 'yLim', [-2.5,0.5] );
	anim.init( );
	anim.attachRobot( robot );

	q = [50; 90] * pi/180;  dq = zeros( 2, 1 );  dt = 0.01;  t = 0;
	while t <= 5
	    M = robot.getMassMatrix( q );
	    C = robot.getCoriolisMatrix( q, dq );
	    G = robot.getGravityVector( q );
	    tau = zeros( robot.nq, 1 );
	    ddq = M \ ( tau - C * dq - G );
	    [ q, dq ] = func_symplecticEuler( q, dq, ddq, dt );
	    robot.updateKinematics( q );
	    anim.update( t );
	    t = t + dt;
	end

Cheat sheet: Python and MATLAB
==============================

.. list-table::
   :widths: 30 38 32
   :header-rows: 1

   * - Quantity
     - Python
     - MATLAB
   * - Forward kinematics :math:`H(q)`
     - ``robot.get_forward_kinematics(q)``
     - ``robot.getForwardKinematics( q )``
   * - Spatial Jacobian :math:`J_s(q)`
     - ``robot.get_spatial_jacobian(q)``
     - ``robot.getSpatialJacobian( q )``
   * - Hybrid Jacobian :math:`J_h(q)`
     - ``robot.get_hybrid_jacobian(q)``
     - ``robot.getHybridJacobian( q )``
   * - Body Jacobian :math:`J_b(q)`
     - ``robot.get_body_jacobian(q)``
     - ``robot.getBodyJacobian( q, nq )``
   * - Mass matrix :math:`M(q)`
     - ``robot.get_mass_matrix(q)``
     - ``robot.getMassMatrix( q )``
   * - Coriolis matrix :math:`C(q,\dot{q})`
     - ``robot.get_coriolis_matrix(q, dq)``
     - ``robot.getCoriolisMatrix( q, dq )``
   * - Gravity vector :math:`G(q)`
     - ``robot.get_gravity_vector(q)``
     - ``robot.getGravityVector( q )``
   * - A point on link 3
     - ``body_id=3, position=[0.1, 0, 0]``
     - ``'bodyID', 3, 'position', [0.1, 0, 0]``
   * - Center of mass of link 3
     - ``body_id=3, position="COM"``
     - ``'bodyID', 3, 'position', "COM"``
   * - Symplectic Euler step
     - ``ex.symplectic_euler(q, dq, ddq, dt)``
     - ``func_symplecticEuler( q, dq, ddq, dt )``

Conventions
===========

* A twist is written as :math:`[v;\,\omega]`: the linear part comes first, the angular part second.
* Links and joints are numbered from 1 to :math:`n` in both languages, as in the lecture.
* The hybrid Jacobian maps :math:`\dot{q}` to the velocity of the point and the angular velocity, both
  expressed in the fixed frame :math:`\{S\}`.
* Gravity acts along :math:`-z` (3D robots) or :math:`-y` (2D robots).
* In MATLAB, write the center of mass with double quotes, ``"COM"``. Single quotes (``'COM'``) are read
  as a 3-element vector.

Examples
========

Both repositories contain the same examples in ``examples/``:

.. list-table::
   :widths: 40 60
   :header-rows: 1

   * - Example
     - What you learn
   * - ``main_double_pendulum`` / ``main_triple_pendulum``
     - passive dynamics, energy conservation
   * - ``main_triple_pendulums``
     - chaotic motion: small changes in the initial condition grow quickly
   * - ``main_cartpole``
     - prismatic and revolute joints
   * - ``main_snake``
     - task-space impedance control
   * - ``main_franka_impedance`` (MATLAB: ``main_franka_IC``)
     - Cartesian impedance control of a 7-DOF robot
   * - ``main_add_kinematics``, ``main_switch_joint``
     - building your own robots
   * - ``main_manipulator_equations``
     - symbolic equations of motion

Help
====

If something does not work, first run the installation test above. Then ask your teaching assistant, or open an issue on
GitHub (`Python issues`_, `MATLAB issues`_). Please include the full error message.

.. _`Exp[licit]-py repository`: https://github.com/explicit-robotics/Explicit-py
.. _`Exp[licit]-MATLAB repository`: https://github.com/explicit-robotics/Explicit-MATLAB
.. _`Python issues`: https://github.com/explicit-robotics/Explicit-py/issues
.. _`MATLAB issues`: https://github.com/explicit-robotics/Explicit-MATLAB/issues
