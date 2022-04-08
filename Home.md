Welcome to the The Big Sort wiki!

This assumes you have a Delta robot and wish to adapt it to sort everyday items, on a conveyor belt or on a solid surface with containers.

The goal is to be able to scan and pick up and place objects, such as LEGOs. 

To do this we intend on utilizing stereo/synchronized cameras, providing the ability to do object detection in real time, as well as create stunning cinematic representations of, and a point cloud for deciding where to target and move the object. 

The primary method of moving the item will be a delta robot able to manipulate with a vacuum suction cup, commonly used for Pick and Place operations withing the PCB industry.

# BOM

## Electrical
- Waveshare IMX219-83 Stereo Camera - https://www.waveshare.com/wiki/IMX219-83_Stereo_Camera
- NVIDIA Jetson Nano 4GB 2 camera FFC ports
- Ring Light

HDMI to FFC adaptors for shielded umblicle for vision

## Vacuum
- Micro Air Pump S63704PS DC 12 V
  24v Alternative: https://www.aliexpress.com/item/1005003983549314.html?spm=a2g0o.productlist.0.0.529d1406f3i8Fe&algo_pvid=37c9fdc7-e1ff-449f-a58e-8220261d7934&algo_exp_id=37c9fdc7-e1ff-449f-a58e-8220261d7934-5&pdp_ext_f=%7B%22sku_id%22%3A%2212000027638276930%22%7D&pdp_pi=-1%3B9.0%3B-1%3B10.45%40salePrice%3BUSD%3Bsearch-mainSearch

- Solenoid valve (?)
- Substitute Pnumatic side intake vacuum suction cup PAT-8   https://www.aliexpress.com/item/1005002247587584.html?srcSns=sns_Copy&spreadType=socialShare&bizType=ProductDetail&social_params=20519628201&aff_fcid=0a6a467ee6a44ea28c497ce861ec215d-1649445378891-07656-_mq3PegK&tt=MG&aff_fsk=_mq3PegK&aff_platform=default&sk=_mq3PegK&aff_trace_key=0a6a467ee6a44ea28c497ce861ec215d-1649445378891-07656-_mq3PegK&shareId=20519628201&businessType=ProductDetail&platform=AE&terminal_id=ca249d3e68b847dda0628f58b03e0094&afSmartRedirect=y

## 3D Printed Parts
- Probe Effector (mdwasp)
- Delta^2 adapter (mdwasp)


Specs
Full steps per rotation: 200
Gear Ratio: 16:1,3:1
Upper Arm Length: should be 259.04
Lower arm length: should be 315
Shoulder Radius: should be 10 or 5 
Shoulder Height: measure table to upper arm axis
Endstop Height: measure table to effector in homing position 
