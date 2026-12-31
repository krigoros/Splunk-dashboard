# Splunk-dashboard

(index="computers" OR index="servers")
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
| stats count AS Total
    count(inv_host) AS Machine
    count(inv_code) AS Code
    count(inv_process_guid) AS GUID
    count(inv_parent_guid) AS ParentGUID
    count(inv_pid) AS PID
    count(inv_image) AS Image
    count(inv_user) AS Utilisateur
    count(eval(inv_origin="observe")) AS Origine_OK
    count(eval(inv_epoch=floor(_time))) AS Repere_OK
    BY index





{
  "title": "INV · Arbre des processus",
  "description": "Indiquez le nom Computer complet. Avec « dernier » et « auto », la recherche remonte depuis maintenant. Avec un GUID et la seconde Unix, elle se centre sur l’événement. Le pivot est orange, les ancêtres bleus, les descendants verts et les autres branches violettes. Le gris signale une création absente.",
  "inputs": {
    "in_pt_guid": {
      "type": "input.text",
      "title": "ProcessGuid ou dernier",
      "options": {
        "token": "pt_guid",
        "defaultValue": "dernier"
      }
    },
    "in_pt_hote": {
      "type": "input.text",
      "title": "Machine · Computer complet",
      "options": {
        "token": "pt_hote"
      }
    },
    "in_pt_repere": {
      "type": "input.text",
      "title": "Seconde Unix ou auto",
      "options": {
        "token": "pt_repere",
        "defaultValue": "auto"
      }
    },
    "in_pt_rayon": {
      "type": "input.dropdown",
      "title": "Intervalle autour du repère",
      "options": {
        "token": "pt_rayon",
        "defaultValue": "300",
        "items": [
          {
            "label": "1 minute",
            "value": "60"
          },
          {
            "label": "5 minutes",
            "value": "300"
          },
          {
            "label": "15 minutes",
            "value": "900"
          },
          {
            "label": "1 heure",
            "value": "3600"
          }
        ]
      }
    },
    "in_pt_origine": {
      "type": "input.dropdown",
      "title": "Origine",
      "options": {
        "token": "pt_origine",
        "defaultValue": "observe",
        "items": [
          {
            "label": "Sysmon observé",
            "value": "observe"
          }
        ]
      }
    }
  },
  "defaults": {
    "tokens": {
      "default": {
        "pt_noeud": {
          "value": "pivot"
        },
        "pt_piece": {
          "value": "aucun"
        }
      }
    }
  },
  "expressions": {},
  "applicationProperties": {},
  "visualizations": {
    "v_bilan": {
      "title": "Périmètre de l’investigation",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_bilan"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_graphe": {
      "title": "Famille du processus · sélectionnez un nœud",
      "type": "splunk.networkGraph",
      "dataSources": {
        "primary": "ds_graphe"
      },
      "options": {
        "layout": "hierarchical",
        "hierarchyDirection": "leftRight",
        "showDirection": "oneWay",
        "linkStyle": "s",
        "preferPorts": "horizontal",
        "nodeHorizontalPadding": 68,
        "nodeVerticalPadding": 25,
        "showZoomControls": true,
        "resultLimit": 500,
        "nodeIconColors": "#FFFFFF",
        "linkColors": "#8299AE",
        "tooltipNodeFields": [
          "Relation",
          "Preuve",
          "Compte",
          "Creation",
          "Connexions",
          "DNS",
          "Fichiers"
        ],
        "source": "> primary | seriesByName('source')",
        "target": "> primary | seriesByName('target')",
        "nodeTexts": "> primary | seriesByName('nodeTexts')",
        "nodeColors": "> primary | seriesByName('nodeColors')",
        "nodeSize": "> primary | seriesByName('nodeSize')",
        "nodeIcons": "> primary | seriesByName('nodeIcons')",
        "nodeIds": "> primary | seriesByName('source')",
        "nodeValues": "> primary | seriesByName('Evenements')"
      },
      "showLastUpdated": false,
      "eventHandlers": [
        {
          "type": "drilldown.setToken",
          "options": {
            "tokens": [
              {
                "token": "pt_noeud",
                "key": "name"
              }
            ]
          }
        }
      ]
    },
    "v_liste": {
      "title": "Arborescence · sélectionnez une ligne",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_liste"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false,
      "eventHandlers": [
        {
          "type": "drilldown.setToken",
          "options": {
            "tokens": [
              {
                "token": "pt_noeud",
                "key": "row.GUID.value"
              }
            ]
          }
        }
      ]
    },
    "v_fiche": {
      "title": "Processus sélectionné · cycle de vie",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_fiche"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_execution": {
      "title": "Contexte d’exécution · données observées ou déclarées",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_execution"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_pivots": {
      "title": "Recentrer l’arbre ou ouvrir la liste sur ce processus",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_pivots"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false,
      "eventHandlers": [
        {
          "type": "drilldown.customUrl",
          "options": {
            "fields": [
              "Recentrer"
            ],
            "url": "/app/search/pt_arbre?form.pt_guid=$row.GUID.value$&form.pt_hote=$row.Machine.value$&form.pt_repere=$row.Repere.value$&form.pt_origine=observe&form.pt_rayon=$pt_rayon|u$",
            "newTab": true
          }
        },
        {
          "type": "drilldown.customUrl",
          "options": {
            "fields": [
              "Classique"
            ],
            "url": "/app/search/pt_filiation?form.pt_guid=$row.GUID.value$&form.pt_hote=$row.Machine.value$&form.pt_repere=$row.Repere.value$&form.pt_origine=observe&form.pt_rayon=$pt_rayon|u$",
            "newTab": true
          }
        }
      ]
    },
    "v_reseau": {
      "title": "Connexions · Sysmon 3",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_reseau"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_dns": {
      "title": "Résolutions DNS · Sysmon 22",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_dns"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_fichiers": {
      "title": "Fichiers créés · Sysmon 11",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_fichiers"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_chrono": {
      "title": "Chronologie du processus · sélectionnez une ligne pour lire son XML",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_chrono"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false,
      "eventHandlers": [
        {
          "type": "drilldown.setToken",
          "options": {
            "tokens": [
              {
                "token": "pt_piece",
                "key": "row.ID.value"
              }
            ]
          }
        }
      ]
    },
    "v_piece": {
      "title": "XML du processus · création par défaut ou événement choisi dans la chronologie",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_piece"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_qualite": {
      "title": "Contrôles sur la machine · les exclusions peuvent concerner d’autres processus",
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_qualite"
      },
      "options": {
        "count": 10,
        "fontSize": "small",
        "headerVisibility": "fixed",
        "tableFormat": {
          "headerBackgroundColor": "#E7EEF5",
          "headerColor": "#19344D"
        }
      },
      "showLastUpdated": false
    },
    "v_cadre": {
      "type": "splunk.table",
      "dataSources": {
        "primary": "ds_cadre"
      },
      "options": {
        "count": 1,
        "fontSize": "small"
      },
      "title": "Paramètres demandés · bornes Unix, début inclus et fin exclue",
      "showLastUpdated": false
    }
  },
  "dataSources": {
    "ds_cadre": {
      "type": "ds.search",
      "name": "CadrePT",
      "options": {
        "query": "| makeresults\n| eval demande=lower(trim(urldecode(\"$pt_guid|u$\"))), h=trim(urldecode(\"$pt_hote|u$\")), origine=urldecode(\"$pt_origine|u$\"), repere=trim(urldecode(\"$pt_repere|u$\")), r=urldecode(\"$pt_rayon|u$\")\n| eval rayon=tonumber(r), ancre=if(repere=\"auto\",floor(now()),tonumber(repere))\n| eval machine_valide=if(match(h,\"^[A-Za-z0-9_][A-Za-z0-9_.-]{0,253}\\\\z\"),1,0),\n guid_valide=if((demande=\"dernier\" AND repere=\"auto\") OR (match(demande,\"^(?:[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}|[{][a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}[}])\\\\z\") AND trim(demande,\"{}\")!=\"00000000-0000-0000-0000-000000000000\"),1,0),\n date_valide=if(repere=\"auto\" OR (match(repere,\"^[0-9]{10}\\\\z\") AND ancre>=now()-2592000 AND ancre<=now()),1,0)\n| eval admissible=if(machine_valide=1 AND guid_valide=1 AND date_valide=1 AND origine=\"observe\" AND in(r,\"60\",\"300\",\"900\",\"3600\"),1,0)\n| eval poste=if(admissible=1,h,\"__PT_INVALIDE__\"), pivot=if(admissible=1,trim(demande,\"{}\"),\"invalide\"),\n debut=if(admissible=1,ancre-rayon,floor(now())-1), fin=if(admissible=1,min(floor(now())+1,ancre+rayon+1),floor(now()))\n| table poste pivot debut fin",
        "queryParameters": {
          "earliest": "-1m",
          "latest": "now"
        },
        "enableSmartSources": true
      }
    },
    "ds_serie": {
      "type": "ds.search",
      "name": "FamillePT",
      "options": {
        "query": "(index=\"windows_computers\" OR index=\"windows_servers\") sourcetype=\"XmlWinEventLog\" source=\"XmlWinEventLog:Microsoft-Windows-Sysmon/Operational\" Computer=\"$CadrePT:result.poste|u$\"\n| where urldecode(\"$CadrePT:result.pivot|u$\")!=\"invalide\" AND mvcount(inv_host)=1 AND lower(inv_host)=lower(urldecode(\"$CadrePT:result.poste|u$\")) AND mvcount(inv_origin)=1 AND inv_origin=\"observe\"\n AND _time>=tonumber(urldecode(\"$CadrePT:result.debut|u$\")) AND _time<tonumber(urldecode(\"$CadrePT:result.fin|u$\"))\n| head 6001\n| eval code=tostring(inv_code), g0=lower(inv_process_guid), p0=lower(inv_parent_guid)\n| eval GUID=if(mvcount(inv_process_guid)=1 AND match(g0,\"^(?:[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}|[{][a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}[}])\\\\z\") AND trim(g0,\"{}\")!=\"00000000-0000-0000-0000-000000000000\",trim(g0,\"{}\"),null()),\n parent=if(code=\"1\" AND mvcount(inv_parent_guid)=1 AND match(p0,\"^(?:[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}|[{][a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}[}])\\\\z\") AND trim(p0,\"{}\")!=\"00000000-0000-0000-0000-000000000000\",trim(p0,\"{}\"),null())\n| eval type_pt=\"E\", ID=sha256(tostring(_time).\"|\".coalesce(GUID,\"?\").\"|\".coalesce(code,\"?\").\"|\".coalesce(_raw,\"\")), Date=strftime(_time,\"%d/%m/%Y %H:%M:%S.%3N %z\")\n| appendpipe [ stats count AS total count(eval(isnull(GUID) OR coalesce(mvcount(code),0)!=1)) AS rejetes\n | eval GUID=\"!\", type_pt=\"B\", ID=\"!\" ]\n| eventstats max(total) AS recus max(rejetes) AS invalides\n| where type_pt=\"B\" OR (recus<=6000 AND isnotnull(GUID) AND mvcount(code)=1)\n| dedup ID\n| eval ImagePT=inv_image, PidPT=tostring(inv_pid), ComptePT=inv_user, Commande=CommandLine, Empreinte=Hashes,\n Integrite=IntegrityLevel, Repertoire=CurrentDirectory, ImageParent=inv_parent_image, PidParent=tostring(ParentProcessId), CompteParent=ParentUser,\n SourceIP=inv_src_ip, DestinationIP=inv_dest_ip, Port=inv_dest_port, Transport=Protocol, Sens=Initiated,\n NomDNS=inv_dns, Reponse=QueryResults, StatutDNS=QueryStatus, Fichier=coalesce(inv_fichier,TargetObject), Brut=_raw\n| eval Activite=case(code=\"1\",\"Création\",code=\"3\",\"Connexion\",code=\"5\",\"Fin\",code=\"11\",\"Fichier\",code=\"22\",\"DNS\",code=\"2\",\"Date du fichier\",code=\"12\",\"Registre · création ou suppression\",code=\"13\",\"Registre · écriture\",code=\"15\",\"Flux de fichier\",code=\"18\",\"Canal nommé\",true(),\"Sysmon \".code),\n Objet=case(code=\"1\",Commande,code=\"3\",coalesce(DestinationIP,\"?\").\":\".coalesce(tostring(Port),\"?\"),code=\"22\",NomDNS,isnotnull(Fichier),Fichier,true(),coalesce(PipeName,ImagePT))\n| fields type_pt _time Date ID GUID parent code Activite Objet Brut ImagePT PidPT ComptePT Commande Empreinte Integrite Repertoire ImageParent PidParent CompteParent SourceIP SourcePort DestinationIP Port Transport Sens NomDNS Reponse StatutDNS Fichier recus invalides\n| appendpipe [ where type_pt=\"E\" AND code=\"1\" AND isnotnull(parent)\n | eval GUID=parent, type_pt=\"D\", mention_image=ImageParent, mention_pid=PidParent, mention_compte=CompteParent, mention_le=_time\n | fields GUID type_pt mention_image mention_pid mention_compte mention_le recus invalides\n | fields - _time _raw ]\n| appendpipe [\n stats count(eval(type_pt=\"E\")) AS Evenements count(eval(type_pt=\"D\")) AS Mentions\n count(eval(code=\"1\")) AS Creations count(eval(code=\"3\")) AS Connexions count(eval(code=\"11\")) AS Fichiers count(eval(code=\"22\")) AS DNS\n min(eval(if(code=\"1\",_time,null()))) AS naissance max(eval(if(code=\"5\",_time,null()))) AS terminaison min(eval(if(type_pt=\"E\",_time,null()))) AS premier\n values(parent) AS Parent values(ImagePT) AS images values(PidPT) AS pids values(ComptePT) AS comptes\n values(eval(if(code=\"1\",Commande,null()))) AS Ligne values(eval(if(code=\"1\",Empreinte,null()))) AS HashesPT\n values(eval(if(code=\"1\",Integrite,null()))) AS NiveauIntegrite values(eval(if(code=\"1\",Repertoire,null()))) AS Dossier\n values(mention_image) AS images_d values(mention_pid) AS pids_d values(mention_compte) AS comptes_d min(mention_le) AS declare\n max(recus) AS Volume max(invalides) AS Invalides BY GUID\n | eventstats max(naissance) AS recente\n | eventstats values(eval(if(isnotnull(naissance) AND naissance=recente,GUID,null()))) AS derniers\n | eval demandePT=urldecode(\"$CadrePT:result.pivot|u$\"), Pivot=if(demandePT=\"dernier\",coalesce(mvindex(derniers,0),\"absent\"),demandePT), debut=tonumber(urldecode(\"$CadrePT:result.debut|u$\")), fin=tonumber(urldecode(\"$CadrePT:result.fin|u$\"))\n | fields - recente derniers demandePT\n | eventstats sum(Evenements) AS Uniques\n | where GUID=\"!\" OR Creations>0 OR Mentions>0 OR GUID=Pivot\n | eval Ambigu=if(Creations>1 OR mvcount(Parent)>1 OR mvcount(images)>1 OR mvcount(pids)>1 OR mvcount(images_d)>1 OR mvcount(pids_d)>1\n  OR (isnotnull(pids) AND isnotnull(pids_d) AND pids!=pids_d)\n  OR (isnotnull(images) AND isnotnull(images_d) AND lower(images)!=lower(images_d)),1,0)\n | eventstats count(eval(GUID!=\"!\")) AS Candidats sum(Ambigu) AS Ambigus max(eval(if(GUID=Pivot,Ambigu,0))) AS DoutePivot\n | where GUID=\"!\" OR (Candidats<=200 AND Ambigu=0)\n | eventstats values(eval(if(GUID!=\"!\",GUID.\"=\".coalesce(tostring(naissance),\"-\").\"=\".coalesce(tostring(terminaison),\"-\"),null()))) AS ages\n | eval rang=if(isnotnull(Parent),mvfind(ages,\"^\".Parent.\"=\"),null()), age=if(isnotnull(rang),split(mvindex(ages,rang),\"=\"),null()),\n  parent_debut=tonumber(mvindex(age,1)), parent_fin=tonumber(mvindex(age,2)),\n  refuse=if(isnotnull(Parent) AND (isnull(rang) OR parent_debut>naissance OR parent_fin<naissance OR parent_fin<parent_debut),1,0),\n  pere=if(refuse=0,Parent,null())\n | fields - ages age rang parent_debut parent_fin\n | eventstats values(eval(if(GUID!=\"!\",GUID.\"=\".coalesce(pere,\"-\"),null()))) AS annuaire sum(refuse) AS Coupures\n | eval trajet=GUID, curseur=GUID, cycle=0, tours=mvrange(0,min(200,max(1,Candidats)))\n | foreach mode=multivalue tours [\n    eval i=if(<<ITEM>>>=0 AND curseur!=\"-\",mvfind(annuaire,\"^\".curseur.\"=\"),null()),\n     suivant=if(isnotnull(i),substr(mvindex(annuaire,i),38),\"-\"),\n     cycle=if(suivant!=\"-\" AND match(trajet,suivant),1,cycle),\n     curseur=if(cycle=1,\"-\",suivant), trajet=if(curseur=\"-\",trajet,curseur.\"/\".trajet)\n   ]\n | fields - annuaire i tours suivant curseur\n | eventstats values(eval(if(GUID=Pivot AND cycle=0,trajet,null()))) AS cheminPivot\n  values(eval(if(GUID=Pivot,pere,null()))) AS perePivot max(eval(if(GUID=Pivot,cycle,0))) AS bouclePivot sum(cycle) AS Cycles\n | eval membre=if(GUID!=\"!\" AND cycle=0 AND substr(trajet,1,36)=substr(cheminPivot,1,36),1,0)\n | where GUID=\"!\" OR membre=1\n | eval Relation=case(GUID=\"!\",null(),GUID=Pivot,\"Pivot\",match(cheminPivot,GUID),\"Ancêtre\",match(trajet,Pivot),\"Descendant\",pere=perePivot,\"Fratrie\",true(),\"Autre branche\"),\n  Preuve=case(Creations=0 AND Mentions>0,\"Parent déclaré\",Creations=0,\"Activité seule\",refuse=1,\"Lien refusé\",isnull(Parent),\"Parent inconnu\",true(),\"Création\"),\n  Image=coalesce(images,images_d,\"Image inconnue\"), PID=coalesce(pids,pids_d,\"?\"), Compte=coalesce(comptes,comptes_d,\"Non observé\"),\n  Nom=mvindex(split(replace(Image,\"\\\\\\\\\",\"/\"),\"/\"),-1), Profondeur=mvcount(split(trajet,\"/\"))-1,\n  Libelle=if(GUID=Pivot,\"[Pivot] \",\"\").Nom.\" · \".PID,\n  Processus=if(Profondeur=0,\"\",replace(replace(trajet,\"[a-f0-9-]{36}/\",\"·  \"),\"[a-f0-9-]{36}\",\"\").\"└ \").Libelle,\n  Creation=coalesce(strftime(naissance,\"%d/%m/%Y %H:%M:%S.%3N %z\"),\"Non observée\"), Fin=coalesce(strftime(terminaison,\"%d/%m/%Y %H:%M:%S.%3N %z\"),\"Non observée\"),\n  Vie=case(isnull(naissance),\"Création absente\",isnull(terminaison),\"Fin non observée\",terminaison<naissance,\"Ordre incohérent\",true(),tostring(round(terminaison-naissance,3)).\" s\"),\n  Repere=floor(coalesce(naissance,premier,declare)), Machine=urldecode(\"$CadrePT:result.poste|u$\")\n | eventstats sum(membre) AS Noeuds count(eval(membre=1 AND Creations=1)) AS Observes count(eval(membre=1 AND Creations=0)) AS Incomplets\n  sum(Evenements) AS Activites max(Profondeur) AS Hauteur count(eval(Relation=\"Autre branche\" OR Relation=\"Fratrie\")) AS Collateraux\n  values(eval(if(membre=1 AND isnotnull(pere),pere.\"=\".GUID,null()))) AS arcs\n | eval Enfants=mvmap(arcs,if(substr(arcs,1,36)=GUID,substr(arcs,38),null())), NbEnfants=coalesce(mvcount(Enfants),0),\n  Copies=if(Volume<=6000,Volume-Invalides-Uniques,0),\n  Periode=strftime(debut,\"%d/%m/%Y %H:%M:%S\").\" au \".strftime(fin,\"%d/%m/%Y %H:%M:%S %z\"),\n  Statut=case(Pivot=\"invalide\",\"Vérifiez le nom Computer, le GUID et la seconde Unix des 30 derniers jours. Utilisez « dernier » avec « auto ».\",\n   Volume>6000,\"Plus de 6 000 événements sur la machine. Réduisez la durée pour afficher l’arbre.\",\n   Candidats>200,\"Plus de 200 processus candidats sur la machine. Réduisez la durée pour afficher l’arbre.\",\n   Volume=0,\"Aucun événement pour cette machine sur cette période. Vérifiez le nom Computer complet et le repère.\",\n   Pivot=\"absent\",\"Aucune création dans cet intervalle. Augmentez la durée ou indiquez un GUID avec sa seconde Unix.\",\n   DoutePivot=1,\"Plusieurs identités pour le GUID demandé. Arbre masqué.\",\n   bouclePivot=1,\"Cycle de filiation sur le pivot. Arbre masqué.\",\n   Noeuds=0,\"Aucune observation de ce GUID dans la fenêtre.\",\n   Ambigus+Cycles+Coupures>0,\"Des événements ou liens ont été écartés sur la machine. Voir les contrôles en bas de page.\",\n   Incomplets>0,\"Une création manque. Les liens reposent sur les GUID observés.\",\n   Invalides>0,\"Famille observée. Certains événements de la machine ne portent pas de GUID exploitable.\",\n   true(),\"Famille observée dans la fenêtre. La collecte peut être partielle.\"),\n  type_pt=if(GUID=\"!\",\"S\",\"N\")\n | fields - arcs\n]\n| eventstats max(eval(if(type_pt=\"N\",1,0))) AS inclus values(eval(if(type_pt=\"N\",Pivot,null()))) AS choix BY GUID\n| where type_pt=\"S\" OR type_pt=\"N\" OR (type_pt=\"E\" AND inclus=1)\n| eval Pivot=coalesce(Pivot,choix)\n| table type_pt GUID Pivot Machine Periode Statut Noeuds Observes Incomplets Activites Hauteur Collateraux Copies Invalides Ambigus Coupures Cycles Candidats Volume trajet pere Parent Enfants NbEnfants Relation Preuve Nom PID Libelle Processus Profondeur Creation Fin Vie Repere Image Compte Ligne HashesPT NiveauIntegrite Dossier Evenements Connexions Fichiers DNS _time Date ID code Activite Objet Brut ImagePT PidPT ComptePT Commande Empreinte Integrite Repertoire ImageParent PidParent CompteParent SourceIP SourcePort DestinationIP Port Transport Sens NomDNS Reponse StatutDNS Fichier",
        "queryParameters": {
          "earliest": "$CadrePT:result.debut$",
          "latest": "$CadrePT:result.fin$"
        }
      }
    },
    "ds_bilan": {
      "type": "ds.chain",
      "name": "PT bilan",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"S\" | table Statut Machine Periode Noeuds Observes Incomplets Activites"
      }
    },
    "ds_graphe": {
      "type": "ds.chain",
      "name": "PT graphe",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\"\n| sort 0 trajet\n| eval source=GUID, target=coalesce(Enfants,\"-\"), nodeTexts=Libelle,\n nodeColors=case(Relation=\"Pivot\",\"#D45B12\",in(Preuve,\"Parent déclaré\",\"Activité seule\"),\"#717D8B\",Relation=\"Ancêtre\",\"#1666BD\",Relation=\"Descendant\",\"#087E67\",true(),\"#7E52AC\"),\n nodeIcons=if(in(Preuve,\"Parent déclaré\",\"Activité seule\"),\"nodeBranch\",\"processor\"),\n nodeSize=if(Relation=\"Pivot\",52,38)\n| mvexpand target\n| eval target=if(target=\"-\",\"\",target)\n| table source target nodeTexts nodeColors nodeIcons nodeSize Relation Preuve Compte Creation Connexions DNS Fichiers Evenements"
      }
    },
    "ds_liste": {
      "type": "ds.chain",
      "name": "PT liste",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" | sort 0 trajet | table Processus Relation Preuve GUID"
      }
    },
    "ds_fiche": {
      "type": "ds.chain",
      "name": "PT fiche",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"N\" | table Nom PID Compte Relation Preuve Creation Fin Vie NbEnfants Evenements"
      }
    },
    "ds_execution": {
      "type": "ds.chain",
      "name": "PT execution",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"N\"\n| eval Chemin=Image, Commande=coalesce(Ligne,\"Non observée\"), Empreintes=coalesce(HashesPT,\"Non observées\"), Integrite=coalesce(NiveauIntegrite,\"Non observée\"),\n Repertoire=coalesce(Dossier,\"Non observé\"), ParentGUID=coalesce(Parent,\"Non observé\"), ParentRelie=coalesce(pere,\"Aucun lien retenu\")\n| table Chemin Commande Empreintes Integrite Repertoire GUID ParentGUID ParentRelie\n| transpose 0 column_name=Attribut | rename \"row 1\" AS Valeur"
      }
    },
    "ds_pivots": {
      "type": "ds.chain",
      "name": "PT pivots",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"N\"\n| eval Recentrer=\"Nouvel arbre\", Classique=\"Liste Classic\"\n| table Recentrer Classique GUID Machine Repere"
      }
    },
    "ds_reseau": {
      "type": "ds.chain",
      "name": "PT reseau",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"E\" AND code=\"3\" | sort 0 - _time\n| table Date Transport SourceIP SourcePort DestinationIP Port Sens"
      }
    },
    "ds_dns": {
      "type": "ds.chain",
      "name": "PT dns",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"E\" AND code=\"22\" | sort 0 - _time | table Date NomDNS StatutDNS Reponse"
      }
    },
    "ds_fichiers": {
      "type": "ds.chain",
      "name": "PT fichiers",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"E\" AND code=\"11\" | sort 0 - _time | table Date Fichier"
      }
    },
    "ds_chrono": {
      "type": "ds.chain",
      "name": "PT chrono",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot) | where type_pt=\"E\" | sort 0 _time ID | table Date code Activite Objet ID"
      }
    },
    "ds_piece": {
      "type": "ds.chain",
      "name": "PT piece",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"N\" OR type_pt=\"E\"\n| eval demande=lower(trim(urldecode(\"$pt_noeud|u$\"),\"{}\"))\n| eventstats max(eval(if(type_pt=\"N\" AND GUID=demande,1,0))) AS trouve\n| where GUID=if(trouve=1,demande,Pivot)\n| eval priorite=case(type_pt=\"E\" AND ID=urldecode(\"$pt_piece|u$\"),0,type_pt=\"E\" AND code=\"1\",1,type_pt=\"E\",2,true(),3)\n| sort 1 priorite _time ID\n| eval Brut=if(type_pt=\"N\",\"Ce parent est mentionné par un enfant. Aucun événement propre au parent dans la fenêtre.\",Brut)\n| table Date code Brut"
      }
    },
    "ds_qualite": {
      "type": "ds.chain",
      "name": "PT qualite",
      "options": {
        "extend": "ds_serie",
        "query": "| where type_pt=\"S\" | table Volume Candidats Copies Invalides Ambigus Coupures Cycles Hauteur Collateraux"
      }
    }
  },
  "layout": {
    "tabs": {
      "items": [
        {
          "layoutId": "arbre",
          "label": "Filiation"
        }
      ]
    },
    "layoutDefinitions": {
      "arbre": {
        "type": "grid",
        "structure": [
          {
            "type": "block",
            "item": "v_bilan",
            "position": {
              "x": 0,
              "y": 0,
              "w": 1200,
              "h": 125
            }
          },
          {
            "type": "block",
            "item": "v_graphe",
            "position": {
              "x": 0,
              "y": 125,
              "w": 720,
              "h": 500
            }
          },
          {
            "type": "block",
            "item": "v_liste",
            "position": {
              "x": 720,
              "y": 125,
              "w": 480,
              "h": 500
            }
          },
          {
            "type": "block",
            "item": "v_fiche",
            "position": {
              "x": 0,
              "y": 625,
              "w": 1200,
              "h": 135
            }
          },
          {
            "type": "block",
            "item": "v_execution",
            "position": {
              "x": 0,
              "y": 760,
              "w": 1200,
              "h": 350
            }
          },
          {
            "type": "block",
            "item": "v_pivots",
            "position": {
              "x": 0,
              "y": 1110,
              "w": 1200,
              "h": 125
            }
          },
          {
            "type": "block",
            "item": "v_reseau",
            "position": {
              "x": 0,
              "y": 1235,
              "w": 1200,
              "h": 225
            }
          },
          {
            "type": "block",
            "item": "v_dns",
            "position": {
              "x": 0,
              "y": 1460,
              "w": 600,
              "h": 225
            }
          },
          {
            "type": "block",
            "item": "v_fichiers",
            "position": {
              "x": 600,
              "y": 1460,
              "w": 600,
              "h": 225
            }
          },
          {
            "type": "block",
            "item": "v_chrono",
            "position": {
              "x": 0,
              "y": 1685,
              "w": 1200,
              "h": 320
            }
          },
          {
            "type": "block",
            "item": "v_piece",
            "position": {
              "x": 0,
              "y": 2005,
              "w": 1200,
              "h": 320
            }
          },
          {
            "type": "block",
            "item": "v_qualite",
            "position": {
              "x": 0,
              "y": 2325,
              "w": 1200,
              "h": 140
            }
          },
          {
            "type": "block",
            "item": "v_cadre",
            "position": {
              "x": 0,
              "y": 2465,
              "w": 1200,
              "h": 125
            }
          }
        ]
      }
    },
    "globalInputs": [
      "in_pt_hote",
      "in_pt_guid",
      "in_pt_repere",
      "in_pt_rayon",
      "in_pt_origine"
    ]
  }
}
