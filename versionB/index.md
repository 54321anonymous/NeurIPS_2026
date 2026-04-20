# Introduction
In this study, we are interested in evaluating both our synthetic dataset generation pipeline and the SAVE editor for removing objects from audio and video. You will be shown a series of sounding videos and asked to rate them based on how well the specified target object has been removed. We leave target object name on the top. 

Link to the survey:
<a href="https://docs.google.com/forms/d/e/1FAIpQLSe3W79IJcW1e_yBV-7RYQalWXhzs2Kgds1rhy3g0HiZp0f7hA/viewform?usp=publish-editor" target="_blank">Click here to open the survey</a>

**Please select Version B at the top. Thanks!**

# Section 1:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: guitar</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: plow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/-24qhP-qEQ0/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/-24qhP-qEQ0/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_3L8swdSZj5w_10.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_3L8swdSZj5w_10.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: person</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 4 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 4 Target<br/>Object: man</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_7GvM1ZhcbdY_10.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_7GvM1ZhcbdY_10.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_98UFwLGP2dM_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_98UFwLGP2dM_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: mop</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 6 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 6 Target<br/>Object: pink toy microwave</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_apkXWaneA9E_390.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_balanced_train_apkXWaneA9E_390.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_CTFoGCpCScY_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_CTFoGCpCScY_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

# Section 2:
<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 1 Target<br/>Object: microphone</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 2 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 2 Target<br/>Object: snowplow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_1p9rsIR1ezk_30.000/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/audioset_eval_1p9rsIR1ezk_30.000/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_mechanisms_9204/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_mechanisms_9204/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 3 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 3 Target<br/>Object: Mercedes-Benz car</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 4 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 4 Target<br/>Object: wooden table</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_motorvehicleroad_25261/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_motorvehicleroad_25261/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_powertool_23510/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_powertool_23510/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 5 Source</strong></td>
    <td style="text-align: center; border-right: 3px solid #ccc; padding-right: 15px;"><strong>Sample 5 Target<br/>Object: train</strong></td>
    <td style="text-align: center; padding-left: 15px;"><strong>Sample 6 Source</strong></td>
    <td style="text-align: center;"><strong>Sample 6 Target<br/>Object: keyboard</strong></td>
  </tr>
  <tr>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_railtransport_46426/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="border-right: 3px solid #ccc; padding-right: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_railtransport_46426/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="padding-left: 15px;">
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_typing_27039/video_audio_src.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="240" height="180" controls>
        <source src="versionB/dataset_pair/kling_typing_27039/video_audio_target.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

# Section 3:

<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/-fDcLLON3zs/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1: Target Object: alarm clock</strong></td>
    <td style="text-align: center;"><strong>Sample 2: Target Object: alarm clock</strong></td>
    <td style="text-align: center;"><strong>Sample 3: Target Object: alarm clock</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/lgvi_zeus/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/mcfm/-fDcLLON3zs/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
      <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/lgvi_audit/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 4: Target Object: alarm clock </strong></td>
    <td style="text-align: center;"><strong>Sample 5: Target Object: alarm clock </strong></td>
    <td style="text-align: center;"><strong>Sample 6: Target Object: alarm clock</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/save/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/vace_zeus/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/vace_audit/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 7: Target Object: alarm clock </strong></td>
    <td style="text-align: center;"><strong>Sample 8: Target Object: alarm clock</strong></td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/videoinpainter_audit/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/-fDcLLON3zs/videoinpainter_zeus/-fDcLLON3zs_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

# Section 4:

<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1: Target Object: plow</strong></td>
    <td style="text-align: center;"><strong>Sample 2: Target Object: plow</strong></td>
    <td style="text-align: center;"><strong>Sample 3: Target Object: plow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/lgvi_zeus/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/lgvi_audit/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/mcfm/audioset_balanced_train_3L8swdSZj5w_10.000/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 4: Target Object: plow</strong></td>
    <td style="text-align: center;"><strong>Sample 5: Target Object: plow</strong></td>
    <td style="text-align: center;"><strong>Sample 6: Target Object: plow</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/save/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/vace_audit/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/vace_zeus/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 7: Target Object: plow</strong></td>
    <td style="text-align: center;"><strong>Sample 8: Target Object: plow</strong></td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/videoinpainter_audit/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/audioset_balanced_train_3L8swdSZj5w_10.000/videoinpainter_zeus/audioset_balanced_train_3L8swdSZj5w_10.000_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

# Section 5

<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_aircraft_22329/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1: Target Object: airplane</strong></td>
    <td style="text-align: center;"><strong>Sample 2: Target Object: airplane</strong></td>
    <td style="text-align: center;"><strong>Sample 3: Target Object: airplane</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/lgvi_audit/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/lgvi_zeus/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/mcfm/kling_aircraft_22329/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 4: Target Object: airplane</strong></td>
    <td style="text-align: center;"><strong>Sample 5: Target Object: airplane</strong></td>
    <td style="text-align: center;"><strong>Sample 6: Target Object: airplane</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/save/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/vace_zeus/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/vace_audit/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 7: Target Object: airplane</strong></td>
    <td style="text-align: center;"><strong>Sample 8: Target Object: airplane</strong></td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/videoinpainter_audit/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_aircraft_22329/videoinpainter_zeus/kling_aircraft_22329_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>

# Section 6:

<div style="text-align: center; margin-bottom: 30px;">
  <video width="320" height="240" controls>
    <source src="versionB/edit_result/kling_mechanisms_9147/save/video_audio_src.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

<table>
  <tr>
    <td style="text-align: center;"><strong>Sample 1: Target Object: bulldozer</strong></td>
    <td style="text-align: center;"><strong>Sample 2: Target Object: bulldozer</strong></td>
    <td style="text-align: center;"><strong>Sample 3: Target Object: bulldozer</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/lgvi_audit/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/mcfm/kling_mechanisms_9147/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/lgvi_zeus/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 4: Target Object: bulldozer</strong></td>
    <td style="text-align: center;"><strong>Sample 5: Target Object: bulldozer</strong></td>
    <td style="text-align: center;"><strong>Sample 6: Target Object: bulldozer</strong></td>
  </tr>
  <tr>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/save/video_audio_generated.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/vace_audit/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td>
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/videoinpainter_audit/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><strong>Sample 7: Target Object: bulldozer</strong></td>
    <td style="text-align: center;"><strong>Sample 8: Target Object: bulldozer</strong></td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/vace_zeus/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
    <td style="text-align: center;">
      <video width="320" height="240" controls>
        <source src="versionB/edit_result/kling_mechanisms_9147/videoinpainter_zeus/kling_mechanisms_9147_combined.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </td>
  </tr>
</table>
