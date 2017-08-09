discretize_posture.m

generate_deflection_sequence.m

get_all_deflection_angles.m

get_angle.m

get_best_sinusoid.m

get_deflection_angle.m

get_distance.m

get_end_point.m

get_posture.m

get_posture_long_fish.m

get_posture_short_fish.m

joint_deflection.m

joint_deflection_animation.m

mean_error.m

root_mean_square_error.m

## discretize_posture
% /*
%    Function: discretize_posture
% 
%    Generates the best approximation based on the given error function of
%    a set of straight discrete joints and a posture (given by a time and a
%    posture function) to mimic.
% 
%    Parameters:
% 
%       joint_lengths - Array of respective lengths of each joint
%                   t - Time value at which to evaluate posture function
%          error_func - Error function to determine error between posture
%                       function and discrete joint arrangement.
%        posture_func - Swimming model function
% 
%    Returns:
% 
%       Array of points representing start and end points of the joints to
%       best approximate the function at the given time.
%       Start point for first (head) joint is (0, 0). Joints oriented in +x
%       direction.
% 
%    See Also:
% 
%       <get_posture>
% */